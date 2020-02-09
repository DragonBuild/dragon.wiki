On a standard project, i7 7700HQ @ 4x2.8Ghz

After deleting .theos and .dragon, respectively (essentially a first-time compile)

Theos: `time make package -j 9`

```
real    0m20.601s
user    0m15.487s
sys     0m10.773s
```

Dragon: `time dragon gen build`

```
real    0m6.190s
user    0m4.865s
sys     0m1.213s
```

Theos: Running `time make package` after that with no changes

```
real    0m13.440s
user    0m6.717s
sys     0m4.458s
```

Dragon: `time dragon build` after that respectively

```
real    0m0.099s
user    0m0.063s
sys     0m0.063s
```

Theos Install Speed: `time make install`

```
real    0m7.267s
user    0m1.558s
sys     0m1.462s
```

Dragon Install Speed: `time dragon install`

```
real    0m4.768s
user    0m0.149s
sys     0m0.117s
```