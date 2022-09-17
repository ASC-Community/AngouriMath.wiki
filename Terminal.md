<h2>AngouriMath.Terminal</h2>

<img width="500" align="right" src="https://raw.githubusercontent.com/asc-community/AngouriMath/245b1a5735c206d919e9dbcaae0483a97ced299e/Sources/Terminal/terminal.gif">

This is a CLI (command line interface) way to communicate with AngouriMath.Interactive. The "language" of communications is F#: great functional-first .NET language.

The terminal itself is made with <a href="https://github.com/spectreconsole/spectre.console">Spectre.Console</a>, <a href="https://github.com/spectreconsole/radline">Radline</a>, and <a href="https://github.com/dotnet/interactive">dotnet/interactive</a>.

As an example of what you can do in it, see a <a href="https://mybinder.org/v2/gh/asc-community/AngouriMathLab/try?filepath=HelloBook.AngouriMath.Interactive.ipynb">Jupyter notebook</a>, demonstrating the <a href="https://www.nuget.org/packages/AngouriMath.Interactive/">AngouriMath.Interactive</a> package.

By default it applies aggressive operators which override the `+`, `-`, `*`, `/`, `**` operators for any pair of object. This is not an F# console, but AngouriMath terminal, after all.

[**[ _download for your system_ ]**](https://am.angouri.org/quickstart/#terminal)
