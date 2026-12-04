# Contributing to WitGit

Thank you for being intrested in contributing. Following guide will explain you how you can do that

## Table of Contents

- [Ways to contribute](#features)
- [Adding a Repository](#creating-a-repository)
- [Editing a Repository](#editing-a-repository)
- [Reporting Bugs](#reporting-bugs)
- [Requesting Features](#requesting-features)

## Ways to contribute

- Adding Repository - For adding a repository to this collection
- Edit Repository - For making changes to an existing repository
- Reporting Bugs - For reporting bugs and issues
- Requesting Features - For suggesting new features or improvements 

## Creating a Repository

When creating a new repository, ensure that all files comply with the current standards. Submit the prepared files for review.

```powershell
git clone --filter=blob:none --no-checkout github//WitGit  aby nie pobierać całego repozytorium
cd WitGit
git sparse-checkout init --cone
git sparse-checkout set template
git checkout main
```
copy the template and change it according to rules then
```powershell
git switch -c name-of-project
git add --sparse name-of-project/
git commit -m "Add name-of-project"
git push -u origin zadanie312
```

## Editing a Repository

If you want to edit your repository you fork it then make changes according to instructions and then request pull
```powershell
git clone --filter=blob:none --no-checkout github//WitGit  aby nie pobierać całego repozytorium
cd WitGit
git sparse-checkout init --cone
git sparse-checkout set your_project
git checkout main
```
make changes
```powershell
git switch -c name-of-project_change
git add .
git commit -m "change name-of-project"
git push -u origin zadanie312_change
```

## Reporting Bugs

If you find a bug, you can report it by submitting an issue.

## Requesting Features

If you have an idea for an improvement, you can submit a feature request by creating an issue.
