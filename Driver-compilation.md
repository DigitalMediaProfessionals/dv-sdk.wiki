To compile the shared library for User-Space Driver:
1. Log in to the board
2. Navigate to the User-Space Driver source folder:
```
$ cd ~/dv-sdk/dv-user-driver
```
3. Execute `make`
```
$ make -j4
```

To install the shared library and header files to system folders:
* Execute
```
$ sudo make install
```
