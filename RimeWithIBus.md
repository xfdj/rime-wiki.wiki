> Building and installing ibus-rime.

# Linux 发行版的软件包

## Archlinux

    pacman -S ibus-rime

## Debian

Rime 已收录于 [Debian Jessie](https://wiki.debian.org/DebianJessie) 及以上版本

    sudo apt-get install ibus-rime # 或 fcitx-rime

## Gentoo

    emerge ibus-rime  # 或 fcitx-rime

## Ubuntu

Rime 已收录于 [Ubuntu 12.10 (Quantal Quetzal)](http://old-releases.ubuntu.com/releases/12.10/) 及以上版本

    sudo apt-get install ibus-rime

安装更多输入方案：（推荐使用 [/plum/](https://github.com/rime/plum) 安装最新版本）

    # 明月拼音（预装）
    sudo apt-get install rime-data-luna-pinyin
    # 双拼
    sudo apt-get install rime-data-double-pinyin
    # 宫保拼音
    sudo apt-get install rime-data-combo-pinyin
    # 注音、地球拼音
    sudo apt-get install rime-data-terra-pinyin rime-data-bopomofo
    # 仓颉五代（预装）
    sudo apt-get install rime-data-cangjie5
    # 速成五代
    sudo apt-get install rime-data-quick5
    # 五笔86、袖珍简化字拼音、五笔画
    sudo apt-get install rime-data-wubi rime-data-pinyin-simp

## Fedora 22+

    sudo dnf install ibus-rime

## Fedora 18/19

    sudo yum install ibus-rime

## OpenSUSE tumbleweed & 15

    sudo zypper in ibus-rime

## Solus

    sudo eopkg it ibus-rime

有手艺、有时间、热心肠的Linux技术高手！ 请帮我把Rime打包到你喜爱的Linux发行版，分享给其他同学吧。

谢谢你们！

# 手动安装

## 前提条件

要编译 Rime，你需要以下工具和库：
  * capnproto (适用于 librime>=1.6)
  * cmake
  * boost >= 1.46
  * glog (适用于 librime>=0.9.3)
  * gtest (可选，推荐给开发者)
  * libibus-1.0
  * libnotify (适用于 ibus-rime>=0.9.2)
  * kyotocabinet (适用于 librime<=1.2)
  * leveldb (适用于 librime>=1.3，替代 kyotocabinet)
  * libmarisa (适用于 librime>=1.2)
  * opencc
  * yaml-cpp

注意：如果你的编译器不完全支持 C++11，请从 https://github.com/rime/librime/tree/oldschool 检出 `oldschool` 分支。

## 编译并安装 ibus-rime

检出仓库：

    git clone https://github.com/rime/ibus-rime.git
    cd ibus-rime

如果你尚未安装依赖项（librime、rime-data），请先安装它们：

    git submodule update --init
    (cd librime; make && sudo make install)
    (cd plum; make && sudo make install)

最后：

    make
    sudo make install

## 配置 IBus

  * 重启 IBus（`ibus-daemon -drx`）
  * 在 IBus 首选项（`ibus-setup`）中，将“中文 - Rime”添加到输入法列表

瞧！

## ibus-rime on Ubuntu 12.04 安装手记

注：这篇文章过时了。

今天天气不错，我更新了一把Ubuntu，记录下安装 ibus-rime 的步骤。

    # 安装编译工具
    sudo apt-get install build-essential cmake

    # 安装程序库
    sudo apt-get install libopencc-dev libz-dev libibus-1.0-dev libnotify-dev

    sudo apt-get install libboost-dev libboost-filesystem-dev libboost-regex-dev libboost-signals-dev libboost-system-dev libboost-thread-dev
    # 如果不嫌多，也可以安装整套Boost开发包（敲字少：）
    # sudo apt-get install libboost-all-dev

    # 下文略……

## ibus-rime on Centos 7
```
yum install -y gcc gcc-c++ boost boost-devel cmake make cmake3
yum install glog glog-devel kyotocabinet kyotocabinet-devel marisa-devel yaml-cpp yaml-cpp-devel gtest gtest-devel libnotify zlib zlib-devel gflags gflags-devel leveldb leveldb-devel libnotify-devel ibus-devel
cd /usr/src

# install opencc
curl -L https://github.com/BYVoid/OpenCC/archive/ver.1.0.5.tar.gz | tar zx
cd OpenCC-ver.1.0.5/
make
make install
ln -s /usr/lib/libopencc.so /usr/lib64/libopencc.so

cd /usr/src
git clone --recursive https://github.com/rime/ibus-rime.git

cd /usr/src/ibus-rime
# 下文略，同前文给出的安装步骤

```