_Пространство имен:_ 
### AI.DSPCore
Имя класса:
### AFHType
Описание класса:
  Типы АЧХ  


## Методы:   
   
   
   
* DoFFT(AI.ComplexVector samples)       
Описание:  Perform a complex fast fourier transform on an array.    
Параметр:      
Имя параметра: samples   
Описание параметра: array of audio samples (imaginary part will be zero)   
   
   
   
* DoIRFFT(AI.ComplexVector complexArray, System.Int32 numSamples)       
Описание:  Perform a complex fast Fourier transform on an array with a specified number of samples.    
Параметры:      
Имя параметра: complexArray   
Описание параметра: array of audio samples (imaginary parts will be zero)   
Имя параметра: numSamples   
Описание параметра: number of samples in longer file   
   
   
   
* RecursiveFFT(System.Numerics.Complex[] complexArray)       
Описание:  Recursively compute the complex fast Fourier transform of an array.  Implemented using a recursive implementation of the Cooley-Tukey radix-2 algorithm: O(n log n)    
Параметр:      
Имя параметра: complexArray   
Описание параметра: array of complexArray (size should be padded with zeros to a length of the first power of 2 equal to or greater than the intial length   
   
   
   
* DoInverseFFT(AI.ComplexVector complexVector)       
Описание:  Recursively compute an inverse complex fast Fourier transform of an array.  Implemented using a recursive implementation of the Cooley-Tukey radix-2 algorithm: O(n log n)    
Параметр:      
Имя параметра: complexVector   
Описание параметра: array of complexArray (size should be padded with zeros to a length of the first power of 2 equal to or greater than the intial length


## Поля:   

  * Low   
  Описание:  ФНЧ    

  * High   
  Описание:  ФВЧ    

  * Rezector   
  Описание:  Режектор    

  * Band   
  Описание:  Полосовой 