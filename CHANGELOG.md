# Changelog

## 1.0.0 - 2026-12-10

### Added
- `new_stack()` LIFO stack factory with push/pop/peek/size/is_empty/clear.
- `new_queue()` FIFO queue factory with enqueue/dequeue/peek/size/is_empty/clear.
- `new_counter(arr)`, `counter_add(c, v)`, `counter_top(c)` string counting helpers.
- `new_set(arr)` set factory with add/has/to_arr/size.
- `set_union`, `set_intersect`, `set_difference` algebra over sets.
- Structured `{ok: false, error: ...}` validation errors on every public function.
