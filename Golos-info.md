This page is wiki about use GOLOS.IO

## Description 
[GOLOS WIKI for developers](https://wiki.golos.io/razrabotchikam.html)

[white paper (rus)](https://steemit.com/ru/@hipster/bumaga-pro-stim-chast-1)

[a few words about golos api](https://github.com/GolosChain/golos/blob/master/documentation/api_notes.md)

[a few words about how to use steem api](https://steemit.com/steem/@xeroc/steem-api)

[extanted steemit api (no wallet api)](https://steemit.com/steem/@klye/an-introduction-to-steemd-api-calls-functions-and-usage)


## Building node

For building node must have:

* [gcc5-6](https://gist.github.com/application2000/73fd6f4bf1be6600a2cf9f56315a2d91)
* [boost 1.58](http://www.boost.org/doc/libs/1_58_0/more/getting_started/unix-variants.html)
* path boost !!!!
* git checkout golos-v0.16.4
* sudo CC=gcc-6.4 CXX=g++-6.4 cmake -DBOOST_ROOT="$BOOST_ROOT" -DCMAKE_BUILD_TYPE=Release .
* sudo make golosd -j4

[node setup](https://wiki.golos.io/3-guides/ubuntu_guide.html)

```
sudo git clone --recursive https://github.com/GolosChain/golos.git
```

## Docker node

mount partition of the golos
```
sudo mount --bind /var/lib/docker/volumes/chain_data/_data /media/multy/Samsung_T5/golos/mainnet/
```