Welcome to the AprenderGitHub wiki!

Para crear una incidencia, use el subcomando gh issue create. Para omitir las preguntas interactivas, incluya las marcas --body y --titl
gh issue create --title "My new issue" --body "Here are more details."

Especificar asignados, etiquetas, hitos y proyectos

gh issue create --title "My new issue" --body "Here are more details." --assignee @me,monalisa --label "bug,help wanted" --project onboarding --milestone "learning codebase"