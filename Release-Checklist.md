1. Write release notes in `NEWS`
2. Run `tito tag --use-version=x.y.z`, where
    * `x = x + 1; y = 0; z = 0` for __major__ releases (significant changes/new features, backwards compatibility is essentially broken)
    * `y = y + 1; z = 0` for __minor__ releases (backwards-compatible changes/features)
    * `z = z + 1` for __bug-fix__ releases (no changes besides bug fixes)
3. Run `git push <remote>` and `git push <remote> <new-version>`
4. Publish a new release for the tag in https://github.com/abrt/reportd/releases/new
5. Packit-as-a-Service should create a PR in dist-git (https://src.fedoraproject.org/rpms/reportd) for all active branches, review and merge them
6. Build packages for Fedora:  
    `$ packit build --dist-git-branch f31,f32,master` (update branch names as needed)
7. Create an update in Bodhi:  
    `$ packit create-update --dist-git-branch f31,f32,master …` (update branch names and pass other arguments as needed, e.g. `--update-notes` and `--update-type`)