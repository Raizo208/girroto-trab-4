# girroto-trab-4
#include <stdio.h>
#include <math.h>

int main(){

    float x, y;
    float x1, y1, r1;
    float x2, y2, r2;
    float d1, d2;

    scanf("%f %f", &x, &y);
    scanf("%f %f %f", &x1, &y1, &r1);
    scanf("%f %f %f", &x2, &y2, &r2);

    d1 = sqrt(pow(x-x1,2) + pow(y-y1,2));
    d2 = sqrt(pow(x-x2,2) + pow(y-y2,2));

    if(d1 <= r1 || d2 <= r2)
        printf("Pouso permitido");
    else
        printf("Pouso nao permitido");

    return 0;
}
