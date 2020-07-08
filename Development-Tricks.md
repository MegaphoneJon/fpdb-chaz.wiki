There are three main processes:
* `fpdb_prerun.pyw` checks that your system requirements are met, and passes back errors if not.
* `fpdb.pyw` is the main fpdb process.
* `HUD_main.pyw` is the main HUD process.

When you turn on auto-import, `fpdb` spawns a subprocess of `HUD_main.pyw`.  I've had a tough time getting VS Code to debug inside subprocesses, but ultimately I found that:
* `fpdb` passes text strings to the `stdin` of the HUD, and nothing else.
* `fpdb` doesn't monitor `stdout` or `stderr` (except on Windows, and only then for quirky compatibility reasons).
* The string that `fpdb` passes is just the hand ID (the primary key in the `Hands` db table) followed by a newline character.

Thus, it's possible to debug the HUD by starting the HUD as the main debug process, then typing in a hand ID and pressing Enter in the Terminal panel.  It should be a hand associated with a currently open table to really test.


#### Next Steps:
* Try to create a parent window so each aux window doesn't have to be its own item on the task bar.
* Try to get the HUD to appear above the table without running into the same problems that Phil Roberts rejected my PR for.
Ideas for each:
https://doc.qt.io/qtforpython/PySide2/QtGui/QWindow.html#PySide2.QtGui.PySide2.QtGui.QWindow.parent
https://doc.qt.io/qtforpython/PySide2/QtGui/QWindow.html#PySide2.QtGui.PySide2.QtGui.QWindow.raise_

Apparently I tried `raise` already, but I wonder if I can manage to only raise when the relevant table has focus.

* `Aux_Base.move_windows` is called every time the poker window moves.  `XTables.topify` is only called on creation of the HUD windows.
* `Aux_Base.__init__` sets `Qt.WindowDoesNotAcceptFocus`.  Removing this allows us to make calls like `RequestActivate()`.
* However, `qwindow.setFlags(qwindow.flags() | ~Qt.WindowDoesNotAcceptFocus)` in `topify` causes the HUD windows to not appear in the task bar.  However, it also prevents the mouseovers from working.  The former is on a subclass of `QWidget`, the latter is on the `QWindow` of that same widget (and only happens on HUD creation, in topify).

**Next Steps**
Ah hell, that boolean logic above is screwed.  To remove a flag, I need AND NOT, not OR NOT.  Playing around with those flags might solve at least the task bar problem.