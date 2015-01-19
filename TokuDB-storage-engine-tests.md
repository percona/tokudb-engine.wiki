## TokuDB storage engine tests
The TokuDB storage engine tests verify some of the internal TokuDB storage engine components.

Build
```
git clone -b ID git@github.com:Tokutek/tokudb-engine
git clone -b ID git@github.com:Tokutek/ft-index
mkdir ft-index/build.debug ft-index/install.debug
pushd ft-index/build.debug
cmake -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=../install.debug ..
make install
```

Run tests
```
pushd tokudb-engine/storage/tokudb
ln -s ../../../ft-index
cd tests
make
make -j8 check
```

Expected results: all tests pass.