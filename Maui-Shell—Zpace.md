Zpace is the compositor, which handles the surfaces and windows and takes care of the workspaces, which is what a Wayland compositor is supposed to do.

Zpace uses the Qt Wayland Compositor API.

In this preview version, Maui Shell includes initial support for workspaces. You can access the workspace overview from the bottom area by sliding up and moving between workspaces, sliding left or right. To create a new workspace, slide up, and then from the dock, a new item should be revealed “+” to add a new workspace.

Zpace will take care of handling window positioning on the different form factors: