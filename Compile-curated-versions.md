To compile `curated/r3884`:

```bash
#!/bin/bash
git clone --depth 1 --branch curated/r3884 https://github.com/DSpeichert/tfs.git tfs-r3884
cd tfs-r3884
./autogen.sh
./configure --enable-mysql --enable-server-diag
make -j4
```