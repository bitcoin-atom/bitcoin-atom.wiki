Mining instructions of the Bitcoin Atom [BCA] project

If you are already set up for Bitcoin (SHA256) mining, there is no need to change mining software or hardware
 
Simply switch ports per the instructions below, and use your new BCA address to receive mined coins:

# Mainnet

- RPC port: 7332
- Address example: AMTJZP4JVWKQJqDNWwXyAC5cAu8BgJApxi


# Testnet

- RPC port: 17332
- Address example: mgJyt3UnhzWkikHHoxnNF948LdGt3dacPy


# Node config

Data directory location (default):

On Windows:
```
C:\Users\YourUserName\Appdata\Roaming\BitcoinAtom
```

On Mac:
```
~/Library/Application Support/BitcoinAtom/
```

On Linux:
```
~/.bitcoinatom/
```

BCA config sample:

atom.conf
```
rpcuser={your username}
rpcpassword={your password}
server=1
daemon=1
listen=1
```

Once the config is set, run the node binary ./atomd on your Mac/Linux (or atomd.exe on Windows)


# Downloads

Bitcoin Atom node for your OS (Windows, Mac, Linux): https://github.com/bitcoin-atom/bitcoin-atom/releases

Bitcoin Atom source code: https://github.com/bitcoin-atom/bitcoin-atom