# Why are you using Unity? Why not use UnrealEngine or Qt3D or straight OpenGL?

Because Unity has a block for a logo.

# Why are you using GitHub? Why not BitBucket or SVN or Mercurial?

Because GitHub has a Cat for a logo.

# Is it OpenSource?

Yes. The source code is BSD 3-clause licensed and artwork is CC0 or CCBY licensed.

# Does gravity/edge mechanics work like in Catherine?

Not yet! We are focusing on the developing the level editor first. Play Mode will come next, but yes, these things will be supported.

# How will you deal with levels that have random chunks like multiplayer and Babel from Catherine 1?

We already have code to generate random blocks but we will need to spend some time understanding what blocks can spawn under what conditions in those cases. However this is somewhat outside the initial scope of the project, which is testing solves for small sets of blocks rather than mimicking the exact play of any particular level of any particular game.

# Are you using Scrum/TDD/XP/etc?

We are using a form of [Agile Software Development](https://en.wikipedia.org/wiki/Agile_software_development) without too much formality or overhead. We do utilize the Projects and Cards features of GitHub and frequent committers give daily-ish updates in our Discord chat but we don't have formal daily/weekly/etc. meetings or anything.

# What formatting style does your code use?

You must be an old-school C developer ;-) That is mostly up to the author of a class, however we mostly follow standard C# capitalization conventions and rely on MonoDevelop and VisualStudio to auto-format code. Anything reasonably readable is perfectly ok, though formatting within a class should try to follow the same conventions.

# What IDE are your developers using?

Whatever they want so long as there are no license restrictions on the code written using it. We recommend MonoDevelop or VisualStudio, however vim, ecmacs, etc will all work fine.