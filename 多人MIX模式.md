当个人模式的楼层和全局模式的楼层混合时，也就是楼层打通，我们需要利用ToolKitBuilder实现IMixStrategy策略。
```
public interface IMixStrategy<T> {
    //通过type得到真正的映射表中的ComponentId
    int getComponentId(int type);
    //通过Type确定对应的映射表
    Class<?> attachClass(int type);
    //传入ViewHolder的Bind中的实体类
    Object getBindItem(int pos, T t);
}
```
### 1.Class<?> attachClass(int type)
获取对应Type的Class对象。
```
1.ClassA - VH1/VH2/VH3/VH4
2.ClassB - VHA/VHB/VHC/VHD
3.全局 - VHa/VHb/VHc/VHd

对应的 当VH1和VHA和VHc混合的时候，假如VH1->1,VHA->2,VHc->3

该方法返回的就是当前type下对应的Class，1->ClassA,2->ClassB,3->null
```
```
@Override
public Class<?> attachClass(int type) {
     if (type == 5) {
         return Product.class;
     }
     if (type <= 4) {
         return PersonModel.class;
     }
     return null;
}
```