Welcome to the Incremental Civilization wiki!

Information and links

* https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/
* https://www.youtube.com/watch?v=wFzmBZpjuAo (about dependency injection / inversion of control)
* https://wpfui.lepo.co/index.html (UI for win 11)
  * https://github.com/lepoco/wpfui/blob/main/src/Wpf.Ui.Gallery/Views/Windows/MainWindow.xaml.cs (github for above)
* https://www.youtube.com/watch?v=mlmyFXJy8gQ (UI for the app)
* https://color.adobe.com/da/explore - N I S H I K I G O - Furniture Design Award 2014

Tools:
* [Figma](https://www.figma.com/files/drafts?fuid=1352913371962686646)
* [LucidChart](https://lucid.app/documents#/documents?folder_id=home)
* Draw.io (desktop)
* Snoop - WPF (desktop)

Views are organized in this heirarchy:
* Shell
  * Screens
    * Pages
* Items
* Shared

Parts
* Resources - Shown in a column on the left
* Buildings - Shown in a column on the right
* Jobs - Show beneath buildings on the home screen
* Research - A new page is show

Progress is handled by events, that is triggered when certain conditions are met.
Progress
* Effect: What it does
* Trigger: a function that returns true when conditions are met (can be generalized into a list of composable triggers: such as a resource trigger, research trigger, etc.)