1. You should be on Linux, or at least, you must be able to run `.sh` shell scripts. Mac may work.

2. You must have launch4j installed and on your PATH. This means you must be able to run `launch4j` on from the command line.

3. Edit `package/package.sh`. Roll the version number. That means, where it shows:
  ```
  export VERSION="0.6.2"
  ```
  change that to:
  ```
  export VERSION="0.6.3"
  ```

4. Commit and push the rolled version.
  ```
  git commit -m "roll version to 0.6.3"
  git push
  ```

5. Merge that commit via pull request into the main repository if necessary. (If you are working off your fork).

6. Run the packaging command.
  ```
  ./package/package.sh
  ```

