
<h3>Basics Types</h3>
    typedef struct structure2{
        char *path;
        int l;
        int h;
        int add;
        int size;
        unsigned char *hex;
    }image;

    typedef struct structure_of_color{
        unsigned char o1;
        unsigned char o2;
        unsigned char o3;
    }color;

    typedef struct structure_of_pixel{
        image img;
        int x;
        int y;
        color couleur;
    }pixel;
<h3>Basics functions</h3>
    <h4>Opening an image</h4>
    To creat a new image use: <br>
        <code>image set_image(char *img_path, int lenght, int hight);</code><br>
    To edit an existing image use:<br>
        <code>image open(char *path);</code>
    <h4>Processing the image</h4>
    <code>void put_pixel(pixel px);</code> Write the pixel (px) in its image.<br>
    <code>pixel get_pixel(image img, int x, int y);</code> Get the pixel which has the coordinates(x,y) from the image img.<br>
    <h4>Save the image</h4>
    <code>void save_image(image img);</code> To save the image.
<h3>Exemple</h3>
<pre>
#include "src/bmp.h"
int main(){

    image img=set_image("french_flag.bmp",256,128);

    color red=rgb(255,0,0);
    color white=rgb(255,255,255);
    color bleu=rgb(0,0,255); 

    pixel px; px.img= img;
    int x,y;

    px.couleur=red;
    for(x=0;x<img.l/3;x++){
        px.x=x;
        for(y=0;y<img.h;y++){
            px.y=y;
            put_pixel(px);
        }
    }

    px.couleur=white;
    for(x=img.l/3;x<2*img.l/3;x++){
        px.x=x;
        for(y=0;y<img.h;y++){
            px.y=y;
            put_pixel(px);
        }
    }

    px.couleur=bleu;
    for(x=2*img.l/3;x<img.l;x++){
        px.x=x;
        for(y=0;y<img.h;y++){
            px.y=y;
            put_pixel(px);
        }
    }

    save_image(img);

    return 0;
}
</pre>

Ce programme produit :<br>
![](https://rlkbdw.bn.files.1drv.com/y4mxRLVw4LV4XTQQtpIaRtXLRx40pX8rcrYUc08cXhUmn3q-0GWPGfvt_1znl56yUkP-EGo-jqP1v7Zzs-NkA7iydPOw-1jYHelXjOcVpGM2GaKPsfk8-BR4hEhUZwBIB5JNxX-ZyVezpVobyPFOY9_BDgocGMkiasHwhRD3nvpktl_TffXMuNkI289xTyDcSmgv8W70oH9uPh8BtEPQR8tDw)