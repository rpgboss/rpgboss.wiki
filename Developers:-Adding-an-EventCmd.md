This guide is for after you've already defined a new function in ScriptInterface.scala, and you want to add an EventCmd in the editor.

Follow the example of this commit:
https://github.com/rpgboss/rpgboss/commit/86d9bc53b2ad83b71d8daf41cf41daf1131692bb

Tips:

1. In EventCmd.scala, the EventCmd's fields must be 'var's and should have default arguments.
  ```
  case class SetWindowskin(var windowskinPath: String = "") extends EventCmd {
    def sections = singleCall("game.setWindowskin", windowskinPath)
  }
  ```

2. In EventCmd.scala, you must list the new EventCmd in the EventCmd.hints list.
  ```
  val hints = ShortTypeHints(List(
    classOf[AddRemoveItem],
    ...
    classOf[SetWindowskin],
    ...
    classOf[WhileLoop])) + EventRenameHints
  ```

3. In EventCmdUI.scala, you must create an EventCmdUI object. The `category` field in the EventCmdUI object defines where in the NewEventCmdDialog the button appears. The NewEventCmdDialog's list of buttons is automatically generated, so defining and listing a new EventCmdUI should be sufficient to add it to the NewEventCmdDialog.
  ```
  object SetWindowskinUI extends EventCmdUI[SetWindowskin] {
    override def category = Windows
    override def title = needsTranslation("Set Windowskin")
    override def getNormalFields(owner: Window, sm: StateMaster,
        mapName: Option[String], model: SetWindowskin) = Seq(
      EventField(getMessage("Windowskin"), new WindowskinField(
          owner, sm, model.windowskinPath, model.windowskinPath = _)))
  }
  ```

4. In EventCmdUI.scala, you must list your new EventCmdUI object in EventCmdUI.eventCmdUis.
  ```
  val eventCmdUis: Seq[EventCmdUI[_]] = List(
      AddRemoveItemUI,
      ...
      SetWindowskinUI,
      ...
      WhileLoopUI)
  ```

5. After your command is successfully added you need to add translationkeys

In ```editor/src/main/resources``` are editorMessages_*.properties files.

Just add everywhere your keys and you are done!