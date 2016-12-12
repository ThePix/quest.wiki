It looks like Alex will be giving up Quest, which raises the question: who will maintain it in the future. In the interests of getting as wide an audience for the code as possible, the page will describe how to look at the underlying code.

Quest is written predominantly in C#, with the UI in Visual BASIC. It exists as a Visual Studio solution, which can be downloaded as a ZIP file from here:

[Download](https://github.com/textadventures/quest)

## Visual Studio

Visual Studio Community 2015 can be used to open the solution, and can be downloaded for free from Microsoft.

[Download](https://www.microsoft.com/en-us/download/details.aspx?id=48146)

## Nuget

Building the solutuion at this point will give you dozens of errors. We need to get Nuget sorted; this will link in other stuff, and resolve most of the errors.

Following instructions [here](http://docs.nuget.org/ndocs/consume-packages/package-restore), go to _Tools > NuGet Package Manager > Package Manager Console_, and when a command prompt appears, type this:
```
Update-Package –reinstall
```
When asked if I wanted to replace stuff I said no to all (L). I then closed the Nunet command line, and at this point, 25 errors, and a few warning.

## References other projects

A solution is made up of several projects, and we need to tell two projects about the other projects in the solution.

Right-click the Editor project, and opened up the properties, going to the references section. In the list of imported namespaces, tick TextAdventures.Quest.Controls.

Similarly for GameBrowser, right-click the Editor project, and open up the properties, going to the references section. This time I had to add TextAdventures.Utility to the list of important namespaces (it was automatically ticked after doing this).

At this point there were no errors, only 4 warnings.

## Rule sets

For the GameBrowser project, still in the properties, go to the code analysis section, following advice [here](http://stackoverflow.com/questions/33637211/vs2015-warning-msb3884-could-not-find-rule-set-file). For the rule set, select "Browse", and then open this file:
```
C:\Program Files (x86)\Microsoft Visual Studio 14.0\Team Tools\Static Analysis Tools\Rule Sets\MinimumRecommendedRules.ruleset
```
I did the same for IASL and Quest projects. This solved three warnings.

## `IsLoadingChanged`

The one remaining warning is this:

> Warning	BC40000	'Public Event IsLoadingChanged As EventHandler(Of IsLoadingChangedEventArgs)' is obsolete: 'IsLoadingChanged is unreliable and will be removed. Use NavStateChanged instead.'.

A bit of research reveals `IsLoadingChanged` has been removed from the current version of CefSharp (and went over a year ago). I had a Google on the replacement, but was surprised how little is out there on it. Googling "NavStateChanged visual basic" got only eight hits, and I do not think any of them had both "NavStateChanged" AND "visual basic" in them.

## Does it work?

Do _Test - Run_ to run the unit tests; for me it said all 85 passed.

Then press F5 to start the editor up, loaded a simple game, and run it.

## What does what?

See [here](http://docs.textadventures.co.uk/quest/developers.html)