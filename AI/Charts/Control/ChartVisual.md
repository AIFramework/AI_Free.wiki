_Пространство имен:_  
**AI.Charts.Control**  
Имя класса:  
**ChartVisual**  
Описание класса:
  Визуальное представление данных (Графики)  


### Методы:   
   
   
   
* _public ChartVisual()_;       
**Описание:  Инициализация "отрисовщика" графиков**    
   
   
   
* _public void VisualData_([ChartData](https://github.com/AIFramework/AI_Free/wiki/ChartData) chartDatas)       
**Описание:  Визуализация графиков**
  * Параметр:  
    * Имя параметра: chartDatas   
    * Описание параметра: Данные графиков   
   
   
   
* _public void AddPlot_([Vector](https://github.com/AIFramework/AI_Free/wiki/Vector) x, [Vector](https://github.com/AIFramework/AI_Free/wiki/Vector) y, string name, Color color, int width = 3, bool isSpline = false, int maxPoint = 3000);       
**Описание:  Создание графика с данными**    

* _public void AddPlot_(string name, Color color, int width = 3, bool isSpline = false)     
**Описание:  Создание графика без данных**  
   
   
   
* _public void AddRadialPlot_([Vector](https://github.com/AIFramework/AI_Free/wiki/Vector) x, [Vector](https://github.com/AIFramework/AI_Free/wiki/Vector) y, string name, Color color, int width = 3, bool isSpline = false, int maxPoint = 3000)       
**Описание:  Создание графика в полярных координатах с данными**   

   
   
   
* _public void AddRadialDegPlot_([Vector](https://github.com/AIFramework/AI_Free/wiki/Vector) x, [Vector](https://github.com/AIFramework/AI_Free/wiki/Vector) y, string name, Color color, int width = 3, int maxPoint = 3000);     
**Описание:  Создание графика в полярных координатах с данными**     

   
   
* _public void AddBar_([Vector](https://github.com/AIFramework/AI_Free/wiki/Vector) x, [Vector](https://github.com/AIFramework/AI_Free/wiki/Vector) y, string name, Color color);      
**Описание:  Создание гистограммы с данными**    

   
   
   
* _public void AddScatter_([Vector](https://github.com/AIFramework/AI_Free/wiki/Vector) x, [Vector](https://github.com/AIFramework/AI_Free/wiki/Vector) y, string name, Color color);       
**Описание:  Создание точечной диаграммы с данными**    

   
   
   
* _public Bitmap ChartImg()_;       
**Описание:  Отрисовка графика**    
   
   
   
* _public void Clear()_;       
**Описание:  Очистка графика**    
   
   
   
* _public void AutoScale()_;       
**Описание:  Масштабирование по умолчанию**    

### Свойства:   

  * _public string ChartName_;   
  **Описание:  Имя графика**    

  * _public string LabelX_;   
  **Описание:  Имя оси X**    

  * public string LabelY;   
  **Описание:  Имя оси Y** 
