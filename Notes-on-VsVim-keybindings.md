[Full list](https://github.com/aburok/mysettings/blob/master/VisualStudio/vscommands.txt)

# Start/stop debugging and running
- [x] TestDriven Debug -> <Leader>td (test debugging)
- [x] TestDriven Run --> <Leader>tc (test continue)
- [x] TestDriven RepeatLastRun --> <Leader>ta (test again) and <Leader>tt
- [x] Debug.Start  --> <Leader>sd (start debugging)
- [x] Debug.StartWithoutDebugging  --> <Leader>sc (start continue)
- [ ] Debug.StopDebugging   --> <Leader>SS (stop) and <Leader>TT (stop test)
- [ ] Build  --> Ctrl-Shift-B
- [ ] Debug.DetachAll 
- [ ] DebuggerContextMenus.ProcessesWindow.ContinueProcess
- [ ] DebuggerContextMenus.ProcessesWindow.DetachProcess
- [ ] DebuggerContextMenus.ProcessesWindow.TerminateProcess  

# While debugging (could this be moved to the left hand?)
- [ ] Debug.StepInto  --> Alt-L
- [ ] Debug.StepOut --> Alt-K
- [ ] Debug.RunToCursor  --> Alt-R
- [ ] EditorContextMenus.CodeWindow.RuntoCursor
- [ ] Debug.SetNextStatement  --> Alt-S
- Debug.AddWatch
- [ ] move up and down the call stack
- DebuggerContextMenus.CallStackWindow.SwitchToFrame
- DebuggerContextMenus.CallStackWindow.UnwindToThisFrame

# Windows
- [x] Debug.Output --> &lt;Leader>wo
- [x] Debug.Immediate  --> &lt;Leader>wi
- [x] Debug.Locals  --> &lt;Leader>wl
- [x] Debug.Modules  --> &lt;Leader>wm
- [x] Debug.Threads --> &lt;Leader>wt
- [x] Debug.Autos  --> &lt;Leader>wa
- [x] Debug.Breakpoints  --> &lt;Leader>wp (points)
- [x] View.BookmarkWindow --> &lt;Leader>wb
- [x] Window.AutoHideAll --> &lt;Leader>wh
- [x] View.FullScreen --> &lt;Leader>wf (Shift+Alt+Enter,)
- [x] Team.Git.GoToGitChanges --> &lt;Leader>wg 
- [x] Tools.CustomizeKeyboard --> &lt;Leader>ws (settings)
- [ ] Tools.Options

# Bookmarks and breakpoints
- [x] Edit.NextBookmark --> NB
- [x] Edit.NextBookmarkInDocument --> nb
- [x] Edit.PreviousBookmark --> PB
- [x] Edit.PreviousBookmarkInDocument --> pb
- [x] Edit.ToggleBookmark --> tb
- [x] Debug.ToggleBreakpoint (F9) --> <Leader>tp
- [x] Debug.EnableBreakpoint --> <Leader>tep (toggle enable point) 
- remove breakpoint (no such command)

# Navigation
- [ ] Scroll down --> Space?
- [ ] Window.PreviousTab --> &lt;Leader>pt 
- [ ] Window.NextTab --> &lt;Leader>nt 
- [x] Window.PinTab --> &lt;Leader>kt (keep tab)
- [x] Window.KeepTabOpen (Ctrl+Alt+Home) --> ot (open tab)
- [x] Edit.PreviousMethod --> &lt;Leader>pm
- [x] Edit.NextMethod --> &lt;Leader>nm
- [x] Edit.GoToDefinition --> &lt;Leader>gd
- [x] Find all references --> gr
- [x] Edit.CompleteWord  --> Ctrl+Space  
- [x] Edit.NavigateTo Bindings:(Global::Ctrl+,,)
- ComparePrevious
- Diff.NextDifference Bindings:(Difference Viewer::F8,)
- Diff.PreviousDifference Bindings:(Difference Viewer::Shift+F8,)
- [x] Edit.PeekDefinition --> &lt;Leader>sd (show definition)
- closing the definition tab
- Edit.QuickFindSymbol --> &lt;Leader>ss (show symbol) (requires 1 parameter)
- [x] Edit.QuickInfo --> &lt;Leader>si (show info)
- View.NavigateBackward Bindings:(Global::Ctrl+-,)
- View.NavigateForward Bindings:(Global::Ctrl+Shift+-,)
- Window.NextTab Bindings:(Global::Ctrl+Alt+PgDn,)

# Outlining
- [x] Edit.CollapsetoDefinitions => co (close outlines)
- [x] Edit.ExpandAllOutlining => oo (open outlines)
- [x] Edit.ToggleOutliningExpansion (toggle one method or block marked with +) => to (toggle outline)
- [ ] Edit.UndoClose

- Edit.StartAutomaticOutlining (dunno)
- Edit.StopHidingCurrent (dunno)
- Edit.StopOutlining
- Edit.ToggleAllOutlining
- Edit.CollapseAllincurrentblock (dunno)
- Edit.CollapseAllOutlining
- Edit.CollapseBlockcurrentblock (dunno)
- Edit.CollapseCurrentRegion (dunno)

# Code manipulation
- [ ] Edit.CommentSelection  --> Ctrl+E, C (does Vim have an existing keybinding?)  
- [ ] Edit.UncommentSelection  --> Ctrl+E, U  
- [x] Edit.IncreaseLineIndent (already handled by VsVim with < and >) 
- [x] Increase/decrease selection indent (visual mode, then < or >).
- [ ] Usings

- Edit.GenerateConstructor
- Edit.GenerateEnumMember
- Edit.GenerateField
- Edit.GenerateMethod
- Edit.GenerateNewType
- Edit.GenerateProperty
- OtherContextMenus.SmartTag.*

# Other
- [ ] Team.Git.CompareWithPrevious
- [ ] Team.Git.CompareWithUnmodified
- [ ] Team.Git.OpenBrowser 
- [ ] Team.Git.OpenCommandPrompt
- [ ] Team.Git.OpenFileExplorer
- [ ] Team.Git.ViewCommitDetails
- [ ] Team.Git.ViewHistory
- [ ] Tools.Zoom
- [ ] Tools.ZoomIn
- [ ] Tools.ZoomOut
- [x] Quick actions (Ctrl+.)
- [ ] tab groups (in Window.*)
- [ ] File.CopyFullPath
- [ ] File.DiffLocalItem
- [ ] Debug.QuickWatch  
- [ ] Debug.ReturnToCallSite  
