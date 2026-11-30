# CPSC 335 Final Project Report

## 1. Team and project
- Project option: **BloodLink**
- Student A (Parts 1, 2, 3, 7): Dominic Dionne
- Student B (Parts 4, 5, 6): Bonnie Yang
- Why we chose this project: We chose this project because the medical field seemed like the most interesting to contribute to. Any work done to help save lives is important.

## 2. Links
- Live app (Streamlit Community Cloud): https://bloodlink-ht69tsayfakg5lohf8vhjq.streamlit.app/
- GitHub repository: https://github.com/imdomlol/BloodLink

## 3. Self-check result
![check_project.py result](docs/check_project.png)

## 4. Big-O table
| Part | Function | Time complexity | One sentence: why |
|---|---|---|---|
| 1 | build_index | O(n) | One pass over the n records, and each dict lookup and insert and each set membership check for duplicates is expected O(1). |
| 2 | merge_sort | O(n log n) | Halving the list gives log n levels of recursion, and merging at each level touches all n items once. |
| 2 | lower_bound | O(log n) | Each loop iteration halves the search range [lo, hi), so it ends after about log2 n steps. |
| 3 | MinHeap.push / pop | O(log n) | The heap is a complete binary tree of height log n, and bubble-up or bubble-down moves at most one level per swap. `peek` is O(1). |
| 4 | greedy_select | O(n log n) | Sorting the items by value/weight with merge sort is O(n log n), and the single pass that takes every item that still fits is O(n). |
| 5 | dp_select | O(n · C) | The table has (n+1) × (C+1) cells and each is filled in O(1) from the row above; walking back to find the chosen items is O(n). |
| 6 | bfs_reachable | O(V + E) | Each node is added to the deque and removed once, and each edge is looked at once from each end. |
| 6 | dijkstra | O((V + E) log V) | Every edge relaxation can push one heap entry, so there are O(V + E) pushes and pops at O(log V) each; outdated entries are skipped when popped. |
| 6 | mst_kruskal | O(E log E) | Sorting the edges with merge sort is O(E log E); each union-find lookup is O(log V) because smaller trees are joined under larger ones, which is no more than the sort. |
| 7 | kmp_search | O(n + m) | Building the failure table is O(m) and the scan is O(n): the text index never moves backwards, and each fallback `j = fail[j-1]` undoes an earlier increment of j, so total fallbacks are bounded by total increments. |
| 8 | tour_brute_force | O(n! · n) | It tries all n! orders of the n stops, and computing each tour's cost takes O(n). |
| 8 | tour_heuristic | O(n²) + O(n³) | Nearest neighbor scans the unvisited stops at each of n steps (O(n²)). Each pass does O(n²) segment reversals, and each costs O(n) to build and price. A small number of passes is enough in practice, so it is polynomial. |

## 5. Doubling test (Speed report tab)

### Test 1: merge_sort (n = number of items)
![merge_sort doubling test from the Speed report tab](docs/merge_sort_doubling_test.png)

| n | seconds | ratio vs previous |
|---|---|---|
| 2,000 | 0.0058 | |
| 4,000 | 0.0135 | 2.33 |
| 8,000 | 0.0310 | 2.30 |
| 16,000 | 0.0619 | 2.00 |
| 32,000 | 0.1242 | 2.00 |

- **Ratio when n doubles:** about 2.0–2.3.
- **Does it match the Big-O?** Yes. For O(n log n), doubling n multiplies the time by 2 · log(2n)/log(n), which is slightly more than 2 (about 2.1 at these sizes). The measured ratios are at or just above 2, as predicted. The extra noise at small n comes from Python overhead such as list slicing, function calls and memory allocation.

### Test 2: kmp_search (n = text length, pattern "abbab", m = 5)
| n | seconds | ratio vs previous |
|---|---|---|
| 20,000 | 0.00285 | |
| 40,000 | 0.00550 | 1.93 |
| 80,000 | 0.01132 | 2.06 |
| 160,000 | 0.02251 | 1.99 |
| 320,000 | 0.04483 | 1.99 |

- **Ratio when n doubles:** about 2.0.
- **Does it match the Big-O?** Yes. With m fixed at 5, O(n + m) is linear in n, so doubling the text should double the time, and the measured ratios are 1.93–2.06. This is a cleaner linear signal than merge sort because KMP has no log factor.

## 6. Greedy vs dynamic programming
Setting: the app's default, **cooler space = 18 slots** with the top 15 units from the priority list as candidates.

| | Units packed | Slots used | Patients helped |
|---|---|---|---|
| Greedy | BU-96787, BU-66155, BU-24676, BU-28077 | 17 of 18 | **76** |
| DP (optimal) | BU-66155, BU-96787, BU-23434, BU-62030, BU-24676 | 18 of 18 | **80** |

Greedy ranks units by patients helped per slot. It takes BU-96787 (10 patients / 2 slots = 5.0), then BU-66155 and BU-24676 (23 / 5 = 4.6 each), then BU-28077 (20 / 5 = 4.0). That fills 17 slots. The next units, BU-23434 and BU-62030, have the same 4.0 ratio but need 3 slots each, so nothing else fits and **1 slot is wasted**.

DP instead swaps BU-28077 (5 slots, 20 patients) for BU-23434 + BU-62030 (6 slots, 24 patients). That uses the full 18 slots and helps **4 more patients**. Greedy only looks at each unit's ratio and commits to it, so it can't see that two smaller units would fit the leftover space better than one large one. DP checks the best answer for every capacity from 0 to 18, so it finds the combination.

A smaller example: at **5 slots**, greedy packs BU-96787 + BU-23434 for 22 patients, while DP packs BU-66155 alone for 23.

## 7. The NP-hard part
Measured with the same code tab 8 runs: drive times from Dijkstra between every pair of stops, with stops added in the order of the app's priority list.

| Stops | Orders tried (n!) | Brute force time | Exact cost | Heuristic time | Heuristic cost |
|---|---|---|---|---|---|
| 6 | 720 | 0.002 s | 96 min | 0.0001 s | 96 min |
| 7 | 5,040 | 0.011 s | 98 min | 0.0001 s | 98 min |
| 8 | 40,320 | 0.104 s | 101 min | 0.0002 s | 101 min |
| 9 | 362,880 | 0.994 s | 101 min | 0.0004 s | 101 min |

- **Up to how many stops does brute force finish in under 5 seconds?** 9 stops, at about 1 second. Each extra stop multiplies the time by about the new stop count (×5.5, ×9.5, ×9.6 from 6 to 9). Ten stops would be 3.6 million orders, about 10 seconds, which is why the app stops running brute force after 9.
- **How far was the heuristic from the exact answer?** For the four stop sets in the table, the heuristic found the exact optimum. It isn't always optimal, though. With the 7 stops Oak Park Surgical, Coastline Hospital, Northridge Community, Mercy General, Lakeside Trauma Center, Riverside Memorial and Harbor Regional, the heuristic's loop takes 96 min while the exact best is 86 min, which is 11.6% worse. Across 450 random 6- to 8-stop sets, the heuristic was optimal in 381 (85%). It always finished in under a millisecond.
- **Why can't we use brute force for 50 stops?** 50 stops means 50! ≈ 3 × 10⁶⁴ orders. Brute force checks about 365,000 orders per second here (362,880 in about 1 second), so 50 stops would take about 8 × 10⁵⁸ seconds, far longer than the age of the universe. TSP is NP-hard: no known algorithm finds the exact answer in polynomial time, so for large routes we accept a fast heuristic that is usually optimal or close to it.

![Route optimizer (tab 8)](docs/route_optimizer.png)

## 8. Limitations
1. **Static, simulated data.** The units, hospitals and courier links are a fixed snapshot. A real system would need live inventory, expiry clocks counting down, and traffic-aware drive times, and the plan would have to be recomputed as they change.
2. **Each decision is solved separately.** The cooler is packed for one courier using a single value (patients helped), and the route is planned separately. A real dispatcher would weigh blood-type compatibility, demand at each hospital and multiple couriers together. Also, brute-force routing only works up to about 9 stops, so larger routes depend on the heuristic, which is not guaranteed to be optimal.

## 9. Contributions
- **Dominic Dionne:** Implemented Parts 1, 2, 3, 7 and 8: the hash index, merge sort and lower-bound binary search, the min-heap with a counter for FIFO tie-breaking, KMP string search, and the brute-force and nearest-neighbor + 2 opt tour solvers. Deployed the app to Streamlit Community Cloud and wrote the README.
- **Bonnie Yang:** Implemented Parts 4. 5. 6: for greedy and dynamic programming algorithms that select blood units for a courier cooler. I also ran check_project.py to combined the code and all eight part passed.
