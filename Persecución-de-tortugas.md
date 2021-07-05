Para que una tortuga persiga a otra, es necesario que la tortuga que persigue se oriente hacia la tortuga perseguida.

def hacia(t1, t2):  
>   lx = t2.xcor()-t1.xcor()  
    ly = t2.ycor()-t1.ycor()  
    lx2 = lx*lx  
    ly2 = ly*ly  
    h = math.sqrt(lx2+ly2)  
    if h == 0:  
        ang = 0  
    else:  
        ang = math.degrees(math.asin(lx/h))  
    if lx < 0 and ly > 0:  
        t1.seth(90)  
        t1.right(ang)  
    elif lx < 0 and ly < 0:  
        t1.seth(270)  
        t1.right(-ang)  
    elif lx > 0 and ly > 0:  
        t1.seth(90)  
        t1.right(ang)  
    elif lx > 0 and ly < 0:  
        t1.seth(270)  
        t1.right(-ang)  
    elif t2.ycor() == t1.ycor() and t2.xcor() < t1.xcor():  
        t1.seth(180)  
    else:  
        t1.dot(20)  
 
[Ejemplo de código de la persecución de ocho tortugas entre sí.](https://github.com/marioherrero/taller-participativo-python/blob/main/perseguir_14.py)  
![perseguir_14_01.png](https://github.com/marioherrero/taller-participativo-python/blob/main/perseguir_14_01.png)