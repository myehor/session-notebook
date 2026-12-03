# Creating a Remote Repository on GitHub

## 1. Create a repository on GitHub

1. Open [GitHub](https://github.com/) and click **New repository**.
2. Enter a repository name.
3. Set the visibility to **Public**.
4. Do not initialize the repository with a README file, because the local repository already contains one.
5. Click **Create repository**.

## 2. Connect the local repository to GitHub

Add the remote repository using its SSH URL:

```bash
git remote add origin git@github.com:USERNAME/REPOSITORY.git
```

`origin` is the default name for the remote repository.

## 3. Verify the remote connection

```bash
git remote -v
```

This command displays the remote repository URLs for fetching and pushing.

## 4. Push local changes to GitHub

```bash
git push -u origin main
```

- `git push` uploads local commits to the remote repository.
- `origin` specifies the remote repository.
- `main` specifies the branch.
- `-u` sets the upstream connection between the local and remote branches.

After the first push, you can simply use:

```bash
git push
```

## 5. Check the repository status

```bash
git status
```

This command shows whether there are any uncommitted changes.