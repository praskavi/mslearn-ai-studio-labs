# Clone a Repository into Another Repository

This cheat sheet explains how to make files from one GitHub repository part of another repository, so the destination repository stores the files directly rather than a reference to a separate repository.

## Choose the right approach

- **Copy/vendor the files** when the destination repository should own an independent copy. Changes to the source repository will not automatically appear in the destination.
- **Use a submodule** when the destination should point to a specific commit in a separate repository. GitHub displays a repository reference, and the submodule has its own remote and permissions.

The steps below copy files into the destination repository. This is the approach used to make `Week6_Assignment/mslearn-ai-vision` part of `mslearn-ai-studio-labs`.

## Copy a fresh repository into a destination

Run these commands in PowerShell. Replace the URL and destination path with your values.

```powershell
$sourceUrl = "https://github.com/OWNER/SOURCE-REPO.git"
$clonePath = Join-Path $env:TEMP "source-repo-copy"
$destinationPath = "Week6_Assignment/source-repo"

git clone --depth 1 $sourceUrl $clonePath
New-Item -ItemType Directory -Force -Path $destinationPath | Out-Null
robocopy $clonePath $destinationPath /E /XD .git /XF .env
if ($LASTEXITCODE -ge 8) { throw "Robocopy failed with exit code $LASTEXITCODE" }
```

`/XD .git` prevents copying the source repository's Git metadata. `/XF .env` excludes files named `.env`; adjust the exclusions if the source uses other local secret files. `robocopy` exit codes from 0 through 7 indicate success or success with differences; 8 or greater indicates failure. Avoid `/MIR` on a non-empty destination unless you intend to delete destination-only files.

Before staging, ensure the destination repository ignores secret files:

```gitignore
.env
```

Review the copied files, then stage only the new folder:

```powershell
git status --short
git add -- $destinationPath
git diff --cached --name-only | Select-String '(^|/)\.env$'
git diff --cached --stat
```

The `Select-String` check should return no `.env` paths. If it finds any, unstage those files and update `.gitignore` before committing.

## Convert an existing submodule

Use this workflow when the destination already contains the source as a submodule. Run commands from the destination repository root and replace the example path as needed.

1. Check the parent and submodule status. Commit or preserve any work inside the submodule first:

   ```powershell
   $path = "Week6_Assignment/mslearn-ai-vision"
   git status --short --branch
   git -C $path status --short --branch
   ```

2. Remove only the gitlink from the parent index. `--cached` leaves the checked-out files in place:

   ```powershell
   git rm --cached -- $path
   ```

3. Edit `.gitmodules` and remove the section for this submodule. Keep other submodule sections, if any. Stage the file after editing:

   ```powershell
   git add -u -- .gitmodules
   ```

   If this was the only submodule, `.gitmodules` can be removed and that deletion staged.

4. Move the nested `.git` file or directory out of the source folder. This preserves its local Git metadata but prevents the parent from treating the folder as an embedded repository:

   ```powershell
   $metadataBackup = ".git/source-repo-submodule-backup"
   if (Test-Path $metadataBackup) { throw "Backup path already exists: $metadataBackup" }
   Move-Item -LiteralPath (Join-Path $path ".git") -Destination $metadataBackup
   ```

   Keep the backup outside the folder being copied. Do not remove it until you are sure you no longer need the submodule's local history.

5. Stage the folder as regular files. Check that its `.gitignore` or the parent `.gitignore` excludes `.env` files first:

   ```powershell
   git check-ignore -v "$path/Labfiles/image-client/python/.env"
   git add -- $path
   ```

6. Verify the result:

   ```powershell
   git ls-files --stage -- $path | Select-Object -First 10
   git diff --cached --name-only -- $path | Select-String '(^|/)\.env$'
   git diff --cached --stat
   git status --short
   ```

   Regular files have index modes such as `100644` or `100755`. A remaining `160000` entry means the path is still a gitlink. The `.env` search should return no matches.

## Commit and push the destination repository

After reviewing the staged paths and confirming no secrets are included:

```powershell
git commit -m "Add source project files"
git push origin main
```

Use the destination repository's configured remote and branch if they are not `origin` and `main`. Once pushed, browse the destination repository on GitHub: the copied folder should open as a normal directory, and `.gitmodules` should no longer contain its old reference.

## Common errors

- **`pathspec ... did not match any files`**: the path is relative to the current repository root. Include the destination folder prefix, or change to the correct repository before running `git add`.
- **GitHub push returns `403`**: the active remote points to a repository where your account lacks write access. Push the destination repository to your own remote; copied files do not require write access to the source repository.
- **GitHub shows a folder link instead of files**: the parent index still contains mode `160000`, or `.gitmodules` still maps the path. Complete the submodule conversion steps and push the parent repository commit.
- **`.env` appears in the staged list**: stop before committing. Add the appropriate ignore rule, unstage the file with `git restore --staged -- <path>`, and confirm it is ignored with `git check-ignore -v <path>`.
