# Marketplace authoring

Every plugin in this marketplace must work across projects. Get project-specific
details from the current request, workspace instructions, or configuration.
Keep repository names, absolute workstation paths, tracker IDs, collaborators,
and project-specific approval or billing rules out of plugin defaults.

Before handing off a new or changed plugin, check its workflow against an
unrelated project. For optional inputs such as a ticket or Git repository,
verify that the workflow also makes sense when the input is absent.
