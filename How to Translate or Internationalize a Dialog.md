# Example Commit

https://github.com/rpgboss/rpgboss/commit/c1ff5f5404cf1e790843d2f318290d263797c76a

# Basic steps

1. Add `import rpgboss.editor.Internationalized._` to the list of imports in that file.
2. Replace all the hardcoded English strings. 

    For example: 
    ```
    row().grid(leftLabel("Default name:")).add(fName)
    ```

    becomes:

    ```
    row().grid(leftLabel(getMessage("Default_name") + ":")).add(fName)
    ```

3. Add the key to the file `editorMessages.properties`:

    ```
    Default_name = Default name
    ```

4. Add the key to any localized properties files, like `editorMessages_fr.properties` for French:

    ```
    Default_name = Nom par défaut
    ```
