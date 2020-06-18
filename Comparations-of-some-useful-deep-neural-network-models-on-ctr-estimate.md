## models
Wide&Deep \
优点：\
融合了一阶线性模型和深度神经网络，既可以学到低阶特征，又可以学得非线性高阶特征，增强了模型的表达能力，提升了模型预测效果, wide部分保证了模型拥有记忆(memorization)能力，deep部分保证了模型的泛化(generalization)能力。\
其中，非线性是激活函数带来的特性，高阶特征是网络的多个隐藏层带来的特性。 \
缺点：\
不是一种end-to-end的深度学习模型，依然需要手动特征工程。\
LR添加手动交叉特征时间复杂度是O(n^2)，而FM自动特征交叉时间复杂度是O(kn)，k为特征对应的隐向量的维度。

DeepFM
优点：\
FM部分与Deep部分共享了原始输入的embedding输入，所以模型整体是一个end-to-end的方式，无需手工特征工程。
缺点：\
FM部分，特征自动交叉会产生很多无用交叉（如何避免，特征分组，对应的输入层权重矩阵要分块，然后块内即组内的特征避免交叉，这样可以减少无用的交叉，同时降低的参数量和计算量）。\
Deep部分，没有考虑用户不同兴趣点之间的一个不同的用户向量表示，即缺少DIN的优势。\
Deep部分之间属于bit-wise方式，即一个特征向量内部的不同元素也会在通过神经网络产生交叉，产生特征噪音（干扰），因此需要FM部分的以vector-wise的特征向量交叉方式，来填充真正的交叉特征。但FM提供了最多的二阶特征交叉，所以后续的论文如DCN，xDeepFM等在此基础上设计了显示的特征交叉网络模块，目的在于显示生成向量级特征间的交叉特征，弥补Deep部分这块的能力缺失。\
无显示vector-wise方式的模型如wide&deep, nfm, din, dien, pnn, fnn等

NFM
优点：\
一种end-to-end的方式，通过加入bi-interaction pooling，使得输入就融合了二阶特征交叉。\
缺点：\
缺少DeepFM,DCN这种显示的特征向量级的交叉，无法弥补Deep部分缺失的能力。\

DCN
deep cross network block

DIN
融入了attention思想，使得用户对item的兴趣点有其相应的权重分布

DIEN
兴趣提取层
兴趣进化层

## comparations
### Architecture
### Implemention
## synthesis