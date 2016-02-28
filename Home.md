Welcome to the SagoDvig wiki!
//Определяем пины для Motor Shield
#define E1   5
#define E2   6
#define H1   4
#define H2   7
//режим управления шаговым мотором
#define FULL_STEP 1 //Двух фазный режим
//Задержка между переключениями обмоток,Определяет скорость вращения.
int delayTime=10;
insigned long startTime;
//Эта функция непосредственно выставляет значение на пинах.
void doStep(boolean E1State, boolean H1State, boolean E2State, boolean H2State)
{
  digitalWrite(E1, E1State);
  digitalWrite(H1, H1State);
  digitalwrite(E2, E2State);
  digitalWrite(H2, H2State);
  delay(delayTime);
}
//Здесь определяется комбинации управляющих импульсов в зависимости от режима.
void rotate(byte rotateMode)
{
  switch (rotateMode)
  {
   case WAVE_DRIVE :