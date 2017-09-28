# EditorConfig File - Wizard 

`ec4e` provides a wizard to create an `.editorconfig` file in a given directory available with `File / New / Other` and `General / EditorConfig File`:

![EditorConfig Wizard New](images/EditorConfigWizardNew.png)

Click on `Next` button, select the folder where you wish to generate an `.editorconfig` file:

![EditorConfig Wizard Page](images/EditorConfigWizardPage.png)

Click on `Finish` button to generate an `.editorconfig` file in the specified folder:

![EditorConfig Wizard Page](images/EditorConfigWizardGeneratedFile.png)

The generated `.editorconfig` file looks like this:

```
# EditorConfig is awesome: http://EditorConfig.org

[*]
indent_style = tab
indent_size = 4
end_of_line = crlf
```

Uses the `Navigator View` to see the generated file since `.editorconfig` starts with a `.` and `Project Explorer` filters all files which starts with a `.`.

Those option values comes from `standard Eclipse preferences`:

 * the values of `indent_style` / `indent_size` options comes from the `Displayed tab width` / `Insert spaces for tabs` of the `Text Editors` preferences:

![TextEditor preferences](images/EditorConfigWizardTextEditorPreferences.png)

 * the values of `end_of_line` option comes from the `New text file line delimiter` of the `Workspace` preferences:

![Workspace preferences](images/EditorConfigWizardWorkspacePreferences.png)