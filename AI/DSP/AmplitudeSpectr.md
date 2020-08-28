_Пространство имен:_ 
### AI.DSP
Имя класса:
### AmplitudeSpectr
Описание класса:
  Амплитудный спектр  


## Конструкторы:   
   
   
   
* AmplitudeSpectr(AI.DSP.Channel channel, System.Boolean isDbScale)       
Описание:  Амплитудный спектр    
Параметры:      
Имя параметра: channel   
Описание параметра: Канал   
Имя параметра: isDbScale   
Описание параметра: Выражать ли в db, 20log(x)   
   
   
   
* AmplitudeSpectr(AI.DSP.Channel channel, System.Func{System.Int32 windowWFunc, AI.Vector} isDbScale, )       
Описание:  Амплитудный спектр    
Параметры:      
Имя параметра: channel   
Описание параметра: Канал   
Имя параметра: windowWFunc   
Описание параметра: Оконная функция   
Имя параметра: isDbScale   
Описание параметра: Выражать ли в db, 20log(x)


## Свойства:   

  * Freq   
  Описание:  Отсчеты частоты    

  * Data   
  Описание:  Амплитуды спектра    

  * Name   
  Описание:  Имя    

  * YLable   
  Описание:  Название шкалы Y    

  * XLable   
  Описание:  Название шкалы X    

  * IsDbScale   
  Описание:  Выводится ли шкала данные по Y в децибелах    

  * LogScaleX   
  Описание:  Логарифмическая ли шкала частот 