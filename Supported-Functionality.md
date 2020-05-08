The following methods are supported:

- ValueTask AddNode(T parent, T node)
- ValueTask SelectNode(T node)
- ValueTask ClearSelect()
- ValueTask SetTheme(string theme)
- ValueTask SetEditable(bool edit)
- ValueTask<bool> IsEditable()
- ValueTask ExpandNode(T node)
- ValueTask CollapseNode(T node)
- ValueTask Expand()
- ExpandToDepth(int depth)
- ValueTask Collapse()