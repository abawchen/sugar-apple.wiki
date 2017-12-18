### Cheatsheet

- Install python3 on mac os:
  ```
  brew install python3
  ```

- Install [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/)
  ```
  pip install virtualenvwrapper
  ```

- Create virtualenv with python3
  ```
  mkvirtualenv -p $(which python3) envname
  ```

---
### Trouble-shooting

- [Failed to install mysqlclient due to `ld: library not found for -lssl`](mysqlclient)
  ```
  ----------------------------------------
  Failed building wheel for mysqlclient
  ...
  ...
    ld: library not found for -lssl
    clang: error: linker command failed with exit code 1 (use -v to see invocation)
    error: command 'clang' failed with exit status 1

  ----------------------------------------
  ```

  Can be solved by:
  ```
  brew install openssl
  export LIBRARY_PATH=$LIBRARY_PATH:/usr/local/opt/openssl/lib/
  ```