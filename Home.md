Welcome to the ILA-Modeling-Verification wiki!

***

### Writing ILAs using the Python API

We will give a brief tutorial on how to write an ILA model using the Python API, with the AES example described in the [arXiv paper](https://arxiv.org/abs/1801.01114). The below figure shows the (partially described) model of the AES ILA.  

<img src="https://github.com/PrincetonUniversity/ILA-Modeling-Verification/wiki/imgs/aes-top-ila.png" width="300">

1. Declare an ILA model.
To write the ILA using the Python API, we first need to declare an ILA object. 
```python
import ila
m = ila.Abstraction("aes")
```

2. Declare the architectural state variables
After create an object to hold the ILA model, the next step is to define the set of architectural states. As shown in the example, there are several state variables, e.g., AesState, Addr, Length, etc. 
```python
aes_state = m.reg('aes_state', 2) % model the AesState as a 2-bit bit-vector (register)
addr = m.reg('aes_addr', 16)      % model the Addr as a 16-bit bit-vector (register)
oplen = m.reg('aes_len', 16)      % model the Length as a 16-bit bit-vector (register)
```

Other instructions of the AES ILA (as shown in the below figure) are modeled similarly. 

<img src="https://github.com/PrincetonUniversity/ILA-Modeling-Verification/wiki/imgs/AES_ILA.png" width="300">