int   data[]   =   new   int[0];    
     
  一般情况下，返回一个null数组不是一个好的选择。当返回数组时，即使数组的长度为零，也会很大的改进你的算法。    
     
 零长度数组一个应用：  一个空的ArrayList比一个NUll好,程序中不用专门去做NULL的判断,直接拿来循环取值就行,虽然取不到.  

```
 public int maxProfit(int[] prices) {
        if(prices==null||prices.length==0)
            return 0;
}
```