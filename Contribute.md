# CONTRIBUTE

8G sector phase2 贡献随机性教程

## 1. 验证上一次参数的正确性

n 为当前目录下最大的值

```sh
./phase2 verify ./sdr_poseidon_8gib__n_small_raw
./phase2 verify ./window_poseidon_8gib__n_small_raw
./phase2 verify ./winning_poseidon_8gib__n_small_raw
```

## 2. phase2 贡献随机性

如果验证没问题后, 就可以接着做下一次贡献, n 为当前目录下最大的值

```sh
./phase2 contribute ./sdr_poseidon_8gib__n_small_raw
./phase2 contribute ./window_poseidon_8gib__n_small_raw
./phase2 contribute ./winning_poseidon_8gib__n_small_raw
```

做出贡献后会生成下一次贡献迭代的文件

- `sdr_poseidon_8gib__n+1_small_raw`
- `window_poseidon_8gib__n+1_small_raw`
- `winning_poseidon_8gib__n+1_small_raw`
