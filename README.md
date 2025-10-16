# Rider-Godot-UX

This repository describes some friction points that I've enctountered while working with Rider + Godot. I gave detailed description, reasons for issues as well as potential improvements.

## Friction point 1

<img width="808" height="234" alt="image (5)" src="https://github.com/user-attachments/assets/49edd973-a2ac-49d7-b2b8-cc4fff0dc458" />

### Description

In the Godot Editor, every node in a scene can have a script attached via the “Attach Script” button.
This button:

- Lets you create a new script file (C#, GDScript, etc.)

- Automatically sets the class name and connects it to the selected node.

In Rider you can edit and create scripts, however not directly attach them to nodes.

### Status of now
There’s no integration right now to create a new script and bind it to a node from Rider. Developers must manually switch back to Godot, click Attach Script, select the file, and return to Rider which breaks flow.

### What for and how?
This feature would improve UX and reduce manual work. It can be simply implemented by adding UI menu, when creating a script from node in "Scene Preview" in Rider and then generating code to map to the node. In my opinion, there is also a lot of potential to this feature beyond mentioned.

## Friction point 2

<img width="681" height="261" alt="image" src="https://github.com/user-attachments/assets/b24b0e75-4a03-4845-b116-dab2fa7c531f" />

### Description

Rider’s QuickDoc feature is a major productivity tool - it’s how developers quickly understand what a method does without leaving the IDE.
For most frameworks (like .NET, Unity, or ASP.NET), hovering a method gives instant explanations, examples, and parameter info.
In Godot, this simply doesn’t happen — the IDE feels “incomplete,” even though the same APIs are documented online.

This leads to constant context switching:

1. I have to open the Godot docs manually.
2. Search for the class or method name.
3. Then return to Rider to continue coding.

It slows down exploration and learning — especially for new Godot users unfamiliar with the API.

### Underlying cause

Godot’s official C# assemblies (GodotSharp.dll, GodotSharpEditor.dll) are shipped without XML documentation files.
Rider’s QuickDoc relies on these XML files to show summaries and parameter tooltips.
So Rider technically supports documentation display - there’s just no data to show.

### Potential improvements
Suggestions for improvement

Smart Documentation Fetcher
- If Rider detects a Godot reference with no XML docs, it could automatically map the symbols to the online Godot docs (e.g., docs.godotengine.org/en/stable/classes/ClassName.html).

- Inline WebDoc Integration: display a condensed version of the API doc (summary, parameters, return type) directly inside Rider’s QuickDoc pane.

- Offline Documentation Sync: provide an optional “Download Godot API Docs” action in Rider to store XML doc files locally for offline QuickDoc.

## Friction point 3

For this point, I would like to share my experience of using Rider-Godot for developing simple 2D platformer game, and difficulties I had with debugging on C#.
Please checkout the video below: 

[![UX of using Rider + Godot](https://img.youtube.com/vi/wmr8Exsx-dw/maxresdefault.jpg)](https://www.youtube.com/watch?v=wmr8Exsx-dw)


