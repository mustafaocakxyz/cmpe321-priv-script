# CMPE 321 Project 3 — Full Video Script

Use this as a teleprompter. Each block has:

- **SAY** — what to speak
- **SHOW** — file, code, or terminal command
- **EXPECT** — what the audience should see

Suggested total length: **25–35 minutes** (Explanation ~18–22 min, Analysis ~10–12 min).

Record in one video with chapters, or split into **Explanation** and **Analysis** as the PDF describes.

---

# PART 0 — Opening (1–2 min)

### SAY

> "This is our CMPE 321 Project 3 submission: a modular DBMS engine in Python. The course tests us by running one file, `archive.py`, with different `config.json` settings — for example LRU versus MRU, or heap scan versus hash index versus B+ tree — without changing the rest of the code.
>
> The engine has four layers: Disk Space Manager, Buffer Manager, File and Index Manager, and Query Processor. Every layer talks to the next through Result objects in `results.py`, which carry data, metadata like cache hits, and success or failure.
>
> In the explanation section I will follow the project guide: Query Processor, File and Index Manager, Buffer Manager, and Disk Space Manager. Then in the analysis section I will present three experiments with tables from our `EXPERIMENTS.md` file."

### SHOW

- Project folder in the IDE (tree view)
- `archive.py`, `config.json`, four package folders

### EXPECT

- Clear view of project layout

---

# PART A — EXPLANATION VIDEO (Section 11)

---

## 11.1 — Query Processor (~5–6 min)

### SAY (overview)

> "Section 11.1 is the Query Processor — layer four, the top of the stack. It does not store data itself. It reads commands from an input file, parses them, calls the File and Index Manager, and writes human-readable output and logs. It also reads statistics counters from the disk and buffer layers for the `explain` and `stats` commands, but it never bypasses those layers to access data directly."

### SHOW — Entry point wiring

**File:** `archive.py` (full file is short)

```python
disk = DiskSpaceManager(config)
buffer = BufferManager(config, disk)
file_idx = FileIndexManager(config, buffer)
qp = QueryProcessor(config, file_idx, buffer, disk)

with open(input_path) as f:
    for line in f:
        line = line.strip()
        if line:
            qp.process(line)

buffer.flush()
```

### SAY

> "Notice the build order: disk, then buffer, then file index, then query processor. After every command we flush the buffer so dirty pages reach disk. The graders run exactly: `python3 archive.py config.json input.txt`."

---

### SHOW — Command parsing

**File:** `query_processor/query_processor.py` — `process` and `_run_command`

Highlight:

- `process()` → try/except → always `_append_log`
- branches: `explain`, `stats` / `stats reset`, `create type`, `create record`, `search record`, `range_search`

### SAY

> "Each input line is one command. We split on spaces. For `explain`, we strip the word explain and run the inner command twice in a sense — first we print a plan, then we execute and print result and statistics. For normal commands we delegate to the file layer and, if there is output, append lines to `output.txt`. Every operation is logged to `log.csv` with a Unix timestamp and success or failure. The engine must not crash on errors — we catch exceptions and log failure."

---

### SHOW — Live demo (PDF sample)

**Terminal:**

```bash
cd "/Users/mustafaocak/Desktop/CMPE321 P3"
rm -f *.db output.txt stats_output.txt log.csv
python3 archive.py config.json input.txt
```

### SAY

> "This is the official sample from the project PDF: type `house`, three records, search, delete, failed search, range search, explain, and stats."

---

### SHOW — `output.txt`

```bash
cat output.txt
```

### EXPECT

```
Atreides Caladan Duke 8000 5000 150
Atreides Caladan Duke 8000 5000 150
--- PLAN ---
Query: search record house Harkonnen
Strategy: bplus_tree
Estimated I/O: 3
--- RESULT ---
Harkonnen GiediPrime Baron 12000 3000 200
--- STATS ---
Actual I/O: ...
Buffer Hits: ...
Buffer Misses: ...
Pages Scanned: ...
```

### SAY

> "The first line is `search record house Atreides`. The second is from `range_search` on wealth between 4000 and 9000 — Atreides has wealth 5000. The explain block shows PLAN, RESULT, and STATS for searching Harkonnen. After we deleted Corrino, a search for Corrino produces no line here — that is correct."

---

### SHOW — `log.csv`

```bash
grep Corrino log.csv
tail -5 log.csv
```

### EXPECT

- `search record house Corrino,failure`
- Other lines end with `success`

### SAY

> "Failures go only to the log, not to `output.txt`. Timestamps use `int(time.time())`. The log is append-only and persists across runs."

---

### SHOW — `stats_output.txt`

```bash
cat stats_output.txt
```

### EXPECT

```
=== STATISTICS ===
Disk I/O: ... reads, ... writes
Buffer Pool: ... requests, ... hits, ... misses (...% hit rate)
Evictions: ... (... dirty writebacks)
Index: bplus_tree, ... nodes visited
Records: ... scanned, ... returned
```

### SAY

> "The `stats` command overwrites `stats_output.txt` with this exact format. Index line reflects `index_strategy` from config. Nodes visited is for hash and B+ tree; heap scan stays low."

---

### SHOW — `explain` code (optional deep dive)

**File:** `query_processor/query_processor.py` — `_run_explain`, `_write_stats`

### SAY

> "For explain we snapshot disk and buffer counters before and after the inner command, then print the delta in the STATS section. Pages scanned comes from the file layer's result object."

---

## 11.2 — File & Index Manager (~7–8 min)

### SAY (overview)

> "Section 11.2 is the File and Index Manager — layer three. This layer understands types, records, pages, the system catalog, and indexes. It never calls the disk module directly; every page access goes through `buffer.get_page` or `buffer.put_page`. The active index strategy comes from config: `heap_scan`, `hash_index`, or `bplus_tree`."

---

### SHOW — Record format

**File:** `file_index_manager/record_codec.py`

Point at:

- `INT_SIZE = 4`, `STR_SIZE = 32`
- `encode_value` / `decode_value` using `struct`
- `TypeSchema`, `record_size`

### SAY

> "We fixed field widths: four-byte signed integers, 32-byte null-padded strings. Each type has at least six fields per project requirement. Record size is the sum of field sizes. String values and type names must be alphanumeric; we also allow underscore in field names so the PDF sample `military_strength` works."

**Quick math on screen (whiteboard or slide):**

> "Example: three strings and three ints → 3×32 + 3×4 = 108 bytes per record. With a 4096-byte page and a 64-byte header, we cap at ten records per page from config."

---

### SHOW — Slotted page layout

**File:** `file_index_manager/slotted_page.py`

Point at:

- `PAGE_MAGIC = b"SLOT"`
- `HEADER_SIZE = 64`
- bitmap, `insert_record`, `iter_records`

### SAY

> "Data pages use an unpacked slotted layout: a header with magic, record count, ten-bit bitmap, and page number; then fixed slots for each record. The bitmap marks which of up to ten slots is occupied. This matches the project requirement for slotted pages with a bitmap."

---

### SHOW — System catalog

**File:** `file_index_manager/catalog.py`

Point at:

- `CATALOG_FILE = "catalog"`
- `load()` / `save()` / `add_type()`
- `TYPE` entries on catalog page 1

### SAY

> "All type metadata lives in `catalog.db` on page one: field names, types, primary key order, and page counts. On startup we load the catalog from disk so the engine survives restarts."

---

### SHOW — Orchestrator

**File:** `file_index_manager/file_index_manager.py`

Point at:

- `create_type` → catalog + allocate first data page + `_init_indexes`
- `create_record` → heap insert + index insert
- `search_record` → branch on `index_strategy`
- `range_search` → hash falls back to heap; B+ tree only helps range on PK field

### SAY

> "Creating a type writes the catalog and creates the relation file. Creating a record inserts into a slotted page via heap access, then updates the hash or B+ tree index if configured. Search by primary key uses the index when available; range on a non-key field scans heap pages."

---

### SHOW — Heap access (baseline)

**File:** `file_index_manager/heap_access.py` — `insert_record`, `find_by_pk`

### SAY

> "Heap scan is the baseline: walk pages one through page-count-minus-one, check slots. No separate index file."

---

### SHOW — Hash index

**File:** `file_index_manager/hash_index.py`

Point at:

- `HASH` header, 128 buckets
- overflow chains `CHN1`
- `lookup`, `insert`, `delete`

**Files on disk after demo:**

```bash
ls -la hash_house.db 2>/dev/null || echo "(create with hash_index config first)"
```

**Quick demo:**

```bash
rm -f *.db
python3 -c "
import json
c=json.load(open('config.json'))
c['index_strategy']='hash_index'
json.dump(c,open('cfg_hash.json','w'),indent=2)
"
python3 archive.py cfg_hash.json input.txt
ls *.db
```

### EXPECT

- `catalog.db`, `house.db`, `hash_house.db`

### SAY

> "Static hash on the primary key: bucket index from hash of PK, collision chains in overflow pages. Equality lookup is fast. Range queries fall back to heap scan — required by the project PDF."

---

### SHOW — B+ tree index

**File:** `file_index_manager/bplus_tree.py`

Point at:

- meta page 1, root pointer
- `lookup`, `insert`, `range_search` on leaves
- leaf sibling links for range

**Demo:**

```bash
rm -f *.db
python3 archive.py config.json input.txt
ls *.db
```

### EXPECT

- `catalog.db`, `house.db`, `btree_house.db`

### SAY

> "B+ tree is stored in `btree_{typename}.db`. Meta is on page one; tree nodes start at page two. Leaves hold keys and pointers to heap page and slot. Range on the primary key can follow leaf chains; our sample range search uses wealth, which is not the PK, so all strategies still scan heap pages for that query."

---

### SHOW — Result objects from file layer

**File:** `results.py` — `RecordResult`, `OperationResult`

### SAY

> "Searches return `RecordResult` with records, pages accessed, and index nodes visited. DDL and DML return `OperationResult` with success and status."

---

## 11.3 — Buffer Manager (~5–6 min)

### SAY (overview)

> "Section 11.3 is the Buffer Manager — layer two. It is an in-memory cache of disk pages. On a hit, we return the page without disk I/O. On a miss, we may evict a page according to LRU or MRU, write it back if dirty, and load the requested page from the disk layer."

---

### SHOW — Config knob

**File:** `config.json`

```json
"buffer_pool_size": 16,
"replacement_policy": "LRU",
```

### SAY

> "Pool size and policy are config-driven. Allowed pool sizes for experiments are 4, 8, 16, 32, and 64."

---

### SHOW — Core logic

**File:** `buffer_manager/buffer_manager.py`

**Block 1 — hit path (`get_page`):**

```python
if page_id in self._pool:
    self.hit_count += 1
    self._pool.move_to_end(page_id)
    ...
    cache_hit=True
```

**Block 2 — miss + eviction:**

```python
if len(self._pool) >= self.pool_size:
    evicted_page_id, dirty_writeback = self._evict_one()
page_result = self.disk.read_page(page_id)
```

**Block 3 — `_evict_one`:**

```python
if self.replacement_policy == "MRU":
    page_id, frame = self._pool.popitem(last=True)   # most recent
else:
    page_id, frame = self._pool.popitem(last=False)  # least recent
if frame.dirty:
    self.disk.write_page(page_id, frame.data)
```

**Block 4 — `flush`:**

```python
for page_id, frame in list(self._pool.items()):
    if frame.dirty:
        self.disk.write_page(page_id, frame.data)
```

### SAY — Pin / unpin (important for PDF)

> "The project guide asks about pin and unpin. We do not use separate pin reference counters. Instead, any page in the pool is resident in memory until it is evicted. When we access a page we move it to the most-recent end of an OrderedDict — that is our recency tracking. A dirty page is marked on `put_page`; it is written to disk on eviction or on `flush` at the end of `archive.py`. So pin means the page is in the pool; unpin means it was evicted or flushed."

---

### SHOW — LRU vs MRU visually (whiteboard)

Draw OrderedDict left → right (LRU end = MRU end):

> "LRU evicts from the **left** — the least recently used. MRU evicts from the **right** — the most recently used. On sequential scans, MRU can evict the page you just touched; that is the sequential flooding idea. We demonstrate numbers in the analysis section."

---

### SHOW — Stats

**File:** `buffer_manager/buffer_manager.py` — `get_stats`

### SAY

> "We track requests, hits, misses, evictions, and dirty writebacks. Hit rate is hits divided by requests."

---

### SHOW — BufferResult

**File:** `results.py` — `BufferResult`

### SAY

> "Every buffer call returns a `BufferResult` with the nested `PageResult`, whether it was a cache hit, which page was evicted if any, and whether a dirty writeback occurred."

---

## 11.4 — Disk Space Manager (~4–5 min)

### SAY (overview)

> "Section 11.4 is the Disk Space Manager — layer one, the only layer that performs real file I/O. It knows nothing about records or SQL — only bytes and page numbers. Each logical file is a separate binary file next to `archive.py`, named like `house.db` or `catalog.db`."

---

### SHOW — Paths

**File:** `paths.py`

```python
BASE_DIR = os.path.dirname(os.path.abspath(__file__))
```

### SAY

> "All outputs and data files live in the same directory as `archive.py`, as required by the project."

---

### SHOW — Page I/O

**File:** `disk_space_manager/disk_space_manager.py`

Point at:

- `read_page` / `write_page` — `seek(offset)` then read/write `page_size` bytes
- `read_count` / `write_count`
- `_log_write` on every write

### SAY

> "We never read an entire file into memory — only one page per syscall. Every write invokes the log_write hook; default is no-op but the hook exists for testing or extension."

---

### SHOW — File header and free list

**File:** `disk_space_manager/file_header.py` + `allocate_page` / `free_page` in `disk_space_manager.py`

### SAY

> "Page zero is the file header: magic DSM1, total page count, and head of a linked free list. Allocating a page reuses a free page or appends at the end. Freeing pushes a page onto the list. Data pages for relations start at page one — page zero is never user data."

---

### SHOW — PageId

**File:** `results.py` — `PageId`

```python
@dataclass(frozen=True)
class PageId:
    file_id: str
    page_num: int
```

### SAY

> "Pages are addressed by file id and page number everywhere in the stack."

---

### SHOW — Binary files

```bash
ls -lh *.db
```

### SAY

> "After running the engine you see binary files. These persist across runs if you flush the buffer."

---

### SAY (close explanation)

> "That completes the four explanation sections. The query processor drives everything; the file layer implements data and indexes; the buffer reduces disk I/O; the disk layer stores bytes. All communication uses Result objects so layers stay interchangeable."

---

# PART B — ANALYSIS VIDEO (Section 12)

**Goal for this section:** Do not only read the table. For each experiment, state **who won and who lost**, then explain **why our numbers may differ from textbook slides** because of **how the PDF defines the workload**, not because the engine is “wrong.”

---

## Intro to analysis (~1 min)

### SAY

> "Section twelve is comparative analysis. The PDF does not give target numbers — it asks for setup, a results table, and an explanation of why each strategy behaved as it did. Our numbers live in `EXPERIMENTS.md`; we reproduce them with `record.txt` or `python3 run_experiments.py`. Common setup: one hundred records, fifty queries, seed forty-two. I/O means disk reads plus writes from the final `stats` line."

### SHOW

- `EXPERIMENTS.md`
- `record.txt` (scroll briefly)

### SAY

> "One honest note up front: if your table looks different from a textbook chart, that is often expected. The assignment’s workload names — sequential, random, range — are not identical to every lecture example. I will call that out in each experiment."

---

## 12.1 — Experiment 1: LRU vs MRU (~5–6 min)

### SAY (setup — what we actually ran)

> "Experiment one compares LRU and MRU on two PDF workloads: **sequential** and **random**. We fixed **buffer pool size to four** and **index_strategy to heap_scan** so we are not mixing in B+ tree index pages. Important: we did **not** use `stats reset`, so the reported I/O includes **one hundred inserts plus fifty queries** — not queries alone. Sequential mode means fifty **full-table** `range_search` commands on the `budget` field — every data page is touched every time. Random mode means fifty **equality searches** on primary key `id`, but still via **heap scan** because we disabled indexes in this experiment."

### SHOW — How to reproduce

```bash
python3 run_experiments.py
# OR record.txt → "## Experiment 1 — LRU vs MRU"
```

### SHOW — Table (`EXPERIMENTS.md`)

| Workload | LRU I/Os | LRU Hit Rate | MRU I/Os | MRU Hit Rate |
|----------|----------|--------------|----------|--------------|
| Sequential | 1744 | 20.8% | 1165 | 48.1% |
| Random | 1443 | 27.4% | 971 | 52.2% |

### SAY — Winners and losers (read the numbers)

> "**Sequential row — MRU wins, LRU loses.** MRU has about eleven hundred sixty-five total I/Os versus seventeen forty-four for LRU, and roughly forty-eight percent hit rate versus twenty-one. That is the opposite of the classic ‘sequential flooding’ slide where MRU is the villain and LRU saves you.
>
> **Random row — MRU wins again, but the gap is smaller.** MRU is nine seventy-one I/Os versus fourteen forty-three for LRU; hit rates fifty-two versus twenty-seven percent. Same direction: MRU lower I/O, higher hits, on both workloads.
>
> So in **our** experiment, MRU is the better policy twice. The PDF still asks us to **discuss sequential flooding** — we do that by explaining **what access pattern we actually measured**, not by pretending LRU won."

### SAY — Why this differs from the textbook (experiment nature, not a bug)

> "Textbook sequential flooding usually means: you scan pages **in order** with a pool **smaller than the file**, and MRU evicts the page you **just touched**, so the **next** page in the scan is always a miss. That story assumes a **tight sequential pass** and immediate reuse of the ‘most recent’ page.
>
> Our PDF **sequential** workload is different: it is **fifty repeated full table scans**, not one pass. With about ten data pages and only **four frames**, each scan cycles page one through ten again and again. With our `OrderedDict` implementation, **MRU evicts from the back** — the most recently used frame — while **older frames at the front can survive** across the ring. On the **next** full scan, early pages like one, two, three are often **still resident**, so MRU gets **more hits** than LRU, which keeps evicting from the **front** and drops page one before the next scan wraps around.
>
> Second factor: **heap_scan** on random equality still walks data pages until the PK is found — it is not a single-page index lookup. Both policies see spread-out data access plus catalog pages.
>
> Third factor: **no stats reset** — inserts dirtied and touched many pages before the fifty queries, so the buffer state and writebacks are part of the total I/O number. That blurs a pure ‘replacement policy only’ story.
>
> **Takeaway for the grader:** We are not claiming MRU is always better. We are claiming that **under this PDF workload, this pool size, and heap_scan**, MRU measured lower I/O. If we reran with query-only stats or a true single sequential pass, the story could change — and we would report that honestly."

### SHOW — Config (only knob that changed)

```json
"buffer_pool_size": 4,
"index_strategy": "heap_scan",
"replacement_policy": "LRU"
```

versus `"MRU"`

### SAY (close 12.1)

> "Modularity point: same code, same workload file — one config field switches policy. The lesson is **measure and explain**, not **force the table to match a slide**."

---

## 12.2 — Experiment 2: Index strategies (~5–6 min)

### SAY (setup — what we actually ran)

> "Experiment two compares **heap_scan**, **hash_index**, and **bplus_tree** on **equality** and **range** queries. After loading one hundred records we run **`stats reset`**, so the table is **query-phase I/O only** — fairer than experiment one. Buffer size is still four. Equality workload: fifty random **PK searches** on `id`. Range workload: fifty random **`range_search` on `budget`** — an integer field, but **not the primary key**. The PDF’s own table marks hash on range as **N/A fallback**; our generator matches that design."

### SHOW — Table (`EXPERIMENTS.md`)

| Query Type | HeapScan I/Os | HashIndex I/Os | B+Tree I/Os |
|------------|---------------|----------------|-------------|
| Equality | 203 | 42 | 11 |
| Range | 504 | 506 (heap fallback) | 502 |

### SAY — Equality row: who won and who lost

> "**Winner on equality: B+ tree** — only **eleven** total I/Os in our run. **Second: hash** — forty-two I/Os. **Clear loser: heap scan** — two hundred three I/Os. So indexes **do** beat the baseline by a wide margin; that part **matches** database intuition.
>
> What **does not** match some textbooks: **hash is not first** — B+ tree is lower than hash. That surprises people who expect ‘hash always wins equality.’ At **N equals one hundred**, our B+ tree is **very shallow** — basically meta page plus one leaf — only a couple of index pages to touch. Hash always reads the **big bucket directory on index page one**, may verify the primary slot with an extra data-page read, then we read the data page again in `search_record`. Small N plus a four-frame buffer favors a **tiny B+ tree** over hash’s per-lookup work. That is **scale and implementation detail**, not ‘hash is broken.’"

### SAY — Range row: who won and who lost (and why it looks like a tie)

> "**No real winner on range — all three lose equally.** Heap five oh four, hash five oh six, B+ tree five oh two I/Os. Nobody ‘dominates’ because **this experiment never tests B+ tree range on the primary key.**
>
> Our code only uses `bplus_tree.range_search` when the range field **is the PK**. The workload generator ranges on **`budget`**, so **all three strategies scan heap data pages** — hash explicitly **falls back** per project spec, and B+ tree does the same for non-PK fields. The PDF **expects** hash not to help on range; similar numbers for B+ tree here are **correct**, not a failure.
>
> If we wanted the textbook picture ‘B+ tree crushes range,’ we would need a **different workload** — for example `range_search` on **`id`**, the PK — and we would say that in the video as a follow-up design choice."

### SHOW — Code path (optional, 30 sec)

**File:** `file_index_manager/file_index_manager.py` — `range_search` branch on `field_index == schema.pk_index`

### SAY

> "This is why reading the experiment setup matters more than memorizing slogans: **equality row tests the index; range row tests heap fallback** with our generator."

### SHOW — Files per strategy

```bash
ls -1 *.db   # after a run: item.db, catalog.db, plus hash_item.db or btree_item.db
```

### SAY (close 12.2)

> "Summary: **heap loses equality**; **indexes win**; **B+ tree beats hash at small N** in our table; **range is a tie** because we ranged on **budget**, not PK — exactly what the assignment’s hash fallback rule implies."

---

## 12.3 — Experiment 3: Buffer pool size (~4 min)

### SAY (setup)

> "Experiment three holds the workload steady: **random PK equality**, **B+ tree index**, **LRU**. We only change `buffer_pool_size` across four, eight, sixteen, thirty-two, and sixty-four. Full run includes inserts plus queries — no stats reset — so this shows **overall** sensitivity to pool size for a realistic mixed phase."

### SHOW — Table (`EXPERIMENTS.md`)

| Buffer Size | I/Os | Hit Rate |
|-------------|------|----------|
| 4 | 1682 | 33.0% |
| 8 | 937 | 66.0% |
| 16 | 247 | 99.3% |
| 32 | 247 | 99.3% |
| 64 | 247 | 99.3% |

### SAY — Winners, losers, and textbook alignment

> "**Winner: larger pools — up to a point.** At four frames we are the loser: sixteen hundred eighty-two I/Os and thirty-three percent hits — the working set does not fit. **Sixteen frames is the knee of the curve:** I/O drops to two forty-seven and hit rate hits **ninety-nine point three percent**. **Thirty-two and sixty-four tie sixteen** — no further gain. **Losers after sixteen: paying for RAM you do not need** in this workload.
>
> This experiment **does** match textbook intuition: bigger buffer → fewer disk reads → higher hit rate → **diminishing returns** once the hot set fits. The interesting number is **where** saturation happens — about **sixteen pages** for one hundred rows, a small B+ tree, and catalog/data files — not the exact I/O counts.
>
> Why plateau? After sixteen, almost every repeated access to the few btree pages and frequently used data pages is a **cache hit**; extra frames stay empty or redundant. That is the story graders want: **buffer pool masks disk latency until working set fits.**"

### SHOW — `config.json`

```json
"buffer_pool_size": 16,
"index_strategy": "bplus_tree",
"replacement_policy": "LRU"
```

### SAY (close 12.3)

> "Only `buffer_pool_size` changes; the engine code is identical. This is the clearest of our three experiments: **behavior matches theory** because the workload directly stress-tests cache capacity."

---

## 12 — Tie experiments together (~45 sec)

### SAY

> "Quick recap. **Experiment one:** MRU beat LRU in our table because **repeated full scans plus four frames** are not the same as the lecture’s single sequential pass — explain, do not apologize. **Experiment two:** indexes beat heap on equality; **B+ tree beat hash at small N**; range was a **three-way tie** because we ranged on **non-PK budget**. **Experiment three:** matches theory — pool growth cuts I/O until the working set fits around sixteen frames. The PDF wants **honest setup plus reasoning**, not a specific magic ordering in every cell."

---

## 12 — Reproducibility (~1 min)

### SAY

> "The PDF requires reproducibility. Our `record.txt` lists every command and config variant. `run_experiments.py` automates the same runs and regenerates `EXPERIMENTS.md`. Anyone with our GitHub repo can rerun and verify the tables."

### SHOW

```bash
head -30 record.txt
```

### SAY

> "Include this repository link and both video links in the submission PDF as required."

---

# Closing (~30 sec)

### SAY

> "Thank you. Our engine implements four modular layers, three index strategies, buffer policies LRU and MRU, full command and logging support, and persisted data on disk. Questions we can walk through the code in the repository."

### SHOW

- `README.md` or repo root

---

# Recording checklist (for you)

| Before recording | Action |
|------------------|--------|
| Clean demo | `rm -f *.db output.txt stats_output.txt log.csv` before live runs |
| Font size | Terminal 14pt+, IDE zoom 125%+ |
| Tabs ready | `archive.py`, `query_processor.py`, `file_index_manager.py`, `buffer_manager.py`, `disk_space_manager.py`, `config.json`, `EXPERIMENTS.md` |
| Chapters | Mark 11.1, 11.2, 11.3, 11.4, 12.1, 12.2, 12.3 in YouTube/editor |
| Honest pin answer | Use 11.3 script verbatim — no fake pin counters |

---

# Optional: one live command per section (quick reference)

```bash
# 11.1
python3 archive.py config.json input.txt && cat output.txt && cat stats_output.txt

# 11.2 hash
python3 archive.py cfg_hash.json input.txt && ls *.db

# 11.3 — mention only; numbers in EXPERIMENTS.md

# 11.4
ls -lh house.db catalog.db

# 12 — all tables
cat EXPERIMENTS.md
```


# 12 — all tables
cat EXPERIMENTS.md
```
