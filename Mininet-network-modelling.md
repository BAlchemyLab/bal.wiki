# Block[Chain] Node classes for Mininet.

[BCNodes] (https://github.com/BAlchemyLab/bal/blob/master/bcnode.py) provides a simple abstraction for interacting with Block[Chains]. Local nodes are simply one or more processes on the local machine.

## BCNode
BCNode is a Node that is running an block[chain] application.

## EthNode
EthNode is a BCNode that is running an Geth application.

## BtcNode
BtcNode is a BCNode that is running an Bitcoin application.

## POWNode
POWNode is a BCNode that is running an POWBlockChain.

## QNode
QNode is a BCNode that is running an QuantumBlockChain application.

# Blockchain Mininet network modelling

Mininet's custom setup for BAL classes balmn.py add several types of hosts:
* btc -- bcnode.BtcNode
* eth -- bcnode.EthNode
* pow -- bcnode.POWNode
* qkd -- bcnode.QNode

For example:
```
mn --custom=balmn.py --host=btc
```

Testing:
```
./bcmn_test.py [host_type]
```