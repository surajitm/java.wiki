   # BigDecimal
      * For getting accurate result in calculation or big number calculation we can use BigDecimal.
      * BigDecimal is a immutable class.
      * We can do all numerical operation with BigDecimal.
      * Method of big decimal:  add(),subtract(),multiply(),divide()  
      * For comparing use compareTo() method.

   # Issues
      * Exception:Non-terminating decimal expansion
        
         Use RoundingMode: import java.math.RoundingMode;
         BigDecimal avg=sum.divide(n,3,RoundingMode.HALF_UP); -> Precesion 3
         Check Java doc for RoundingMode. 
    
  
   #More about RoundingMode: