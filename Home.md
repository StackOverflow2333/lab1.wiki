
***
Wiki 感想1.0
发现的问题：

1. main函数中针对不同种类的饮品偶尔出现的				
`order = new CoffeeBeverage();
order = new Espresso();`
 这样这种毫无意义的做法，我们将其第一句删掉。

2. 在size和description的有关处理中，有很多重复的代码，将其写在父类中（在这一步骤中，将sizeFactor由接口变为了抽象类），可以删减大量的重复代码。
  包括：
setSize(),sizeCost(),getDescription()

3. 在Size的修改中为了考虑今后更改代码可以方便，将main函数等调用size的部分封装好，使得再次添加size时只需要更改sizeFactor,和Based的类，不再需要修改main函数

4. main函数里的计算价格方法单独分出来作为function，main函数里只负责调用，这样在扩展时只需要增加新的function，而不用大改main函数。
