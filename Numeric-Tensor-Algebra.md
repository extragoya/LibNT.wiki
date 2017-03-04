LibNT and NTToolbox allow you to program directly in numeric tensor (NT) algebra. You may be thinking. What is numeric tensor (NT) algebra, and why should I care?

First, we assume you are familiar with matrix/vector (MV) algebra and computations, and also the need for technical computing frameworks. A woefully brief primer can be found [here](https://github.com/extragoya/LibNT/wiki/MV-algebra-&-technical-computing-frameworks).

MV algebra allows you to express operations, like linear transforms, in an incredibly efficient and powerful manner, e.g., if we wrote out the following explicitly

<a href="https://www.codecogs.com/eqnedit.php?latex=\mathbf{Y}=\mathbf{AX}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mathbf{Y}=\mathbf{AX}" title="\mathbf{Y}=\mathbf{AX}" /></a>,

it would have to be expressed with something like:

<a href="https://www.codecogs.com/eqnedit.php?latex=\forall&space;i,j:&space;y_{ij}=\sum_{k}a_{ik}x_{kj}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\forall&space;i,j:&space;y_{ij}=\sum_{k}a_{ik}x_{kj}" title="\forall i,j: y_{ij}=\sum_{k}a_{ik}x_{kj}" /></a>,

which basically means that we perform a dot product for every row of <a href="https://www.codecogs.com/eqnedit.php?latex=a_{ik}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?a_{ik}" title="a_{ik}" /></a> with every column of <a href="https://www.codecogs.com/eqnedit.php?latex=x_{kj}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_{kj}" title="x_{kj}" /></a>. When we sum across indices, this means that we perform an inner product. In this case we perform an inner product across the columns and rows of <a href="https://www.codecogs.com/eqnedit.php?latex=a_{ik}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?a_{ik}" title="a_{ik}" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=x_{kj}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_{kj}" title="x_{kj}" /></a>, respectively. In the above, the index <a href="https://www.codecogs.com/eqnedit.php?latex=k" target="_blank"><img src="https://latex.codecogs.com/gif.latex?k" title="k" /></a> is used for this purpose. On the other hand, when we match every combination of two or more indices, this means we perform an outer product. In this case, we perform an outer product across the rows and columns of <a href="https://www.codecogs.com/eqnedit.php?latex=a_{ik}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?a_{ik}" title="a_{ik}" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=x_{kj}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_{kj}" title="x_{kj}" /></a>, respectively. The indices <a href="https://www.codecogs.com/eqnedit.php?latex=i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?i" title="i" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=j" target="_blank"><img src="https://latex.codecogs.com/gif.latex?j" title="j" /></a> are used to express these outer products. 

compactly can be used to express 
Notice how efficient the algebra is, it's understood that 
