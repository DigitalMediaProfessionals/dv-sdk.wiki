The repository is split up in submodules. The root repository is setup to use the stable version of each submodule.

The `master` branch of each repository is protected.  
When you start developing, first check out a new branch to work:  
```git checkout -b <new branch name>```

Please test your code before you commit.  
And use `clang-format -style=Google -i` to format the code style.  
(Except for `dv-kernel-driver` repository, which should use Linux kernel coding style,  
and for the `tool` repository, which should follow the Python PEP8 coding style.)

After you are done with the modification and want to merge with the master branch,  
push your branch by `git push origin <new branch name>`.  
Then send a `Merge Request` from the `Repository` -> `Branched` page to one of the repository master.