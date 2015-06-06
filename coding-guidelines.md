* except in a few specific cases, sibling components (from `getSibling`) should be treated as read-only. If you want to change a variable in another component, use a messsage!

* don't remove components at runtime. Because component dependencies are not well watched and no dependency tree is in place, removing a component at runtime might break another component, causing a `nullPointer` error.