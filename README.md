Default/incomplete selection (`select_tasks(tasks)` or `mode="incomplete"`) returns unfinished tasks ("Write plan", "Ask reviewer") in their original order.
Passing `mode="all"` returns all tasks ("Read brief", "Write plan", "Ask reviewer") in their original order.
Completed tasks are filtered/hidden in the default view only; stored records are not deleted or mutated.
Empty input returns `[]`, and an unknown mode raises `ValueError`.
