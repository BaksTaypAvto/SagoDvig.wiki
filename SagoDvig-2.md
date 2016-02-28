    goStep(1,1,0,0);
    goStep(0,0,1,1);
    goStep(1,0,0,0);
    goStep(0,0,1,0);
    break;
   case FULL_STEP;
    goStep(1,1,1,1);
    goStep(1,0,1,1);
    goStep(1,0,1,0);
    goStep(1,1,1,0);
    break;
   case HELP_STEP;
    goStep(1,1,0,0);
    goStep(1,1,1,1);
    goStep(0,0,1,1);
    goStep(1,0,1,1);
    
    goStep(1,0,0,0);
    goStep(1,0,1,0);
    goStep(0,0,1,0);
    goStep(1,1,1,0);
    break;
  }
}
  void setup()
  {
    //настраиваем ножки на выход
    for (int i=4; i<8; ++i)
     pinMode(i, OUTPUT);
   startTime=millis();
  }
  void loop()
  {
   // Узнаём время прошедшее с начало работы в миллисекундах
   unsigned long loopTime=millis()-startTime;
   // Переведём его в секунды 
   unsigned int timeInSecond=loopTime/1000;
   // Шагаем! Каждую секунду режим управления будет меняться.
   rotate(timeInSecond % 3);
  }
