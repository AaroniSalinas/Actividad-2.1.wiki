Librerías necesarias
```Python
#include <stdio.h>
#include <stdlib.h>
```
Obtención de imagen original y declaración de la nueva imagen (transformada).
```Python
int main()
{
    FILE *image, *outputImage, *lecturas;
    image = fopen("imagenPrueba.bmp","rb");          //Imagen original a transformar
    outputImage = fopen("imagenPruebaT.bmp","wb");    //Imagen transformada
```
Declaración de variables necesarias
```Python
    long ancho;
    long alto;
    unsigned char r, g, b;               //Pixel
    unsigned char* ptr;
    int red[255]={0};
    int blue[255]={0};
    int green[255]={0};
    int gray[255]={0};
    unsigned char xx[54];
    int cuenta = 0;
```
Copiar la imagen original
```Python
    for(int i=0; i<54; i++) {
      xx[i] = fgetc(image);
      fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }
```
Obtener ancho y alto de ambas imágenes e imprimir
```Python
    ancho = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
    alto = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];
    printf("largo img %li\n",alto);
    printf("ancho img %li\n",ancho);
```
Obtener valores RGB de la imágen, así como el gris de cada pixel
```Python
    ptr = (unsigned char*)malloc(alto*ancho*3* sizeof(unsigned char));
    while(!feof(image)){
      b = fgetc(image);
      g = fgetc(image);
      r = fgetc(image);
      unsigned char pixel = 0.21*r+0.72*g+0.07*b;
```
Rellenar los arreglos para conocer los valores del histograma
```Python
      blue[b]+=1;
      green[g]+=1;
      red[r]+=1;
      gray[pixel]+=1;
      ptr[cuenta] = pixel; //b
      ptr[cuenta+1] = pixel; //g
      ptr[cuenta+2] = pixel; //r
      cuenta++;
    }  
```
Imprimir los valores dependiendo del histograma que deseamos conocer. (Descomentar el necesario)
```Python
//    /*
    printf("RED \n");
    for (int i = 0; i<255; i++){
      printf("%d \n", red[i]);
    }
//    */
//    /*
    printf("BLUE \n");
    for (int i = 0; i<255; i++){
      printf("%d \n", blue[i]);
    }
//    */
//    /*
    printf("GREEN \n");
    for (int i = 0; i<255; i++){
      printf("%d \n", green[i]);
    }
//    */
//    /*
    printf("GRAY \n");
    for (int i = 0; i<255; i++){
      printf("%d \n", gray[i]);
    }
//    */
Código de cierre
```Python
    cuenta = ancho;
    for (int i = 0; i < alto*ancho*3; ++i) {
      fputc(ptr[i+(cuenta*3)+2], outputImage);
      fputc(ptr[i+(cuenta*3)+1], outputImage);
      fputc(ptr[i+(cuenta*3)], outputImage);
      cuenta--;
      if (cuenta == 0){
        cuenta = ancho;
      }
    }

    free(ptr);
    fclose(image);
    fclose(outputImage);
    return 0;
}
```