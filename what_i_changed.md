# What I changed (built and tested)

Patch: `alloc_free_step.patch`, covering `include/jig/spring.hpp` and `src/spring.cpp`.

| Where | Replace | With |
|---|---|---|
| `spring.hpp`, `State` and `ArcRec` | `std::string group;` | `int group = -1;` |
| `spring.hpp`, private members | nothing | `m_arcs`, `m_groupStart` and `m_groupMembers` (index ranges per group) |
| `spring.cpp`, `Configure` | `st.group = sp.group;` | `st.group = GroupId(pts, i);`, then build the group index ranges once |
| `spring.cpp`, `Step`, line ~314 | `std::vector<ArcRec> arcs(n);` | reuse `m_arcs`, reset only `valid` |
| `spring.cpp`, `Step`, line ~431 | `acos(...)` then `if (ang > maxAng)` | `if (Dot(dir, dir0) < cosMax)`, with `cosMax = cos(maxAng)` computed once per point per frame |
| `spring.cpp`, cohesion block | the `std::map<string, vector<int>>` | loop over the group ranges: sum, count, then apply |

## Verification

- **Same output:** old and new code run over 1600 frames (400 frames in each of four configs: default, cohesion 0, cohesion 1, and hinge with cohesion 0.5), driven by a root pulse and bounce like the test harness. All 288,000 pose values matched with zero difference.
- **Allocations:** 6 per frame down to 0.
- **Speed:** 1.55-2.0 us per frame before and 1.56-1.65 us after, across three runs. The run-to-run noise is as large as the gain, so no speedup is claimed. The win is no heap traffic and consistent timing.
- **One caveat:** the `cosMax` comparison could differ from the old `acos` test by one float step exactly at the cone boundary. It didn't in these runs.
- **Not run:** the existing test suite, `compare_js`, and the editor. Only old against new with a custom harness.
