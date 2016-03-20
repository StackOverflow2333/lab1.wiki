
Wiki 感想1.0
发现的问题：
1.main函数中针对不同种类的饮品偶尔出现的
				order = new CoffeeBeverage();
				order = new Espresso();
 这样这种毫无意义的做法，我们将其第一句删掉。
2.在size和description的有关处理中，有很多重复的代码，将其写在父类中（在这一步骤中，将sizeFactor由接口变为了抽象类），可以删减大量的重复代码。
  包括：
         setSize(),sizeCost(),getDescription()
3.在Size的修改中为了考虑今后更改代码可以方便，将main函数等调用size的部分封装好，使得再次添加size时只需要更改sizeFactor,和Based的类，不再需要修改main函数

4.在main函数中，把最初的旧的计算方式作为一个单独的方法oldCal，新的方法将输入string分割后调用旧方法计算，也作为单独的方法newCal，main函数里只负责判断调用哪一个函数。如果需要扩展新的方法，再单独作为一个new function，main函数里永远只负责调用。