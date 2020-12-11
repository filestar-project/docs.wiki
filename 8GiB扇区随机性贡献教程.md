# 介绍

FileStar即将推出8GiB扇区。8GiB扇区的零知识证明参数生成过程中，可以由多位参与者来共同贡献随机性。当前我们正在由开发团队进行随机性的贡献，如果你愿意参与到贡献过程中来，需要拥有高性能的服务器和较大的带宽，然后联系开发团队获得参数文件并完成贡献操作。

## 编译程序
```sh
git clone https://github.com/filestar-project/rust-fil-proofs.git
cd rust-fil-proofs/filecoin-proofs
cargo build --release --bin phase2
```

## 获得文件

请联系开发团队，提供一个你服务器的文件传输方式，我们会将约50GB的参数文件传过去。

## 验证上一轮参数的正确性

其中n为上一轮的序号，需要根据参数文件名进行选择。过程耗时近一天，可跳过这一步。

```sh
./phase2 verify ./sdr_poseidon_8gib__n_small_raw
./phase2 verify ./window_poseidon_8gib__n_small_raw
./phase2 verify ./winning_poseidon_8gib__n_small_raw
```

## phase2 贡献随机性

做下一轮贡献，过程耗时约一小时。

```sh
./phase2 contribute ./sdr_poseidon_8gib__n_small_raw
./phase2 contribute ./window_poseidon_8gib__n_small_raw
./phase2 contribute ./winning_poseidon_8gib__n_small_raw
```

做出贡献后会生成下一轮贡献迭代的文件，然后通过文件传输方式传给下一位参与者。

- `sdr_poseidon_8gib__n+1_small_raw`
- `window_poseidon_8gib__n+1_small_raw`
- `winning_poseidon_8gib__n+1_small_raw`

## 生成贡献后签名文件

```sh
gpg -a -o sdr_poseidon_8gib__n+1_small_raw.contrib.sig --detach-sign sdr_poseidon_8gib__n+1_small_raw.contrib
gpg -a -o window_poseidon_8gib__n+1_small_raw.contrib.sig --detach-sign window_poseidon_8gib__n+1_small_raw.contrib
gpg -a -o winning_poseidon_8gib__n+1_small_raw.contrib.sig --detach-sign winning_poseidon_8gib__n+1_small_raw.contrib
```
