# mi-primer-notebook-en-Colab-variables-y-tipos
mi primer notebook en Colab: variables y tipos

https://colab.research.google.com/drive/1H1h7m9l2TYwG4R64-ayMcwLPHPmYEdIP#scrollTo=haubObxz42n1

print("Hola, Big Data")


lineas=  8
tickets =  1000
tiendas=  120
total=lineas*tickets*tiendas
print("el total de lineas de tickets es:",total)


tiendas=120
camaras_por_tienda=3
lecturas_por_hora=12
lecturas_aldia=lecturas_por_hora*24*camaras_por_tienda*tiendas
lecturas_al_anio=lecturas_aldia*365
print(lecturas_aldia)
print(lecturas_al_anio)


tiendas=120
camaras_por_tienda=3
lecturas_por_hora=12
Bytes_por_lectura=46
Bytes_aldia=lecturas_por_hora*24*camaras_por_tienda*tiendas*Bytes_por_lectura
Megas_aldia=Bytes_aldia/1000000
gigas_aldia=Megas_aldia/1000
Megas_al_anio=Megas_aldia*365
gigas_al_anio=Megas_al_anio/1000
lecturas_aldia=lecturas_por_hora*24*camaras_por_tienda*tiendas
lecturas_al_anio=lecturas_aldia*365
print(f"lecturas al dia :{lecturas_aldia}")
print("lecturas al anio :",lecturas_al_anio)
print(f"Gigas al año: {gigas_al_anio:.2f} MB al dia")
print(f"Megas al dia:{Megas_aldia:.2f} GB al ano")

Visitas=250000
Clicks=12
Clicks_aldia=Visitas*Clicks
Bytes_click=220
Clicks_aldia= Visitas*Clicks
Bytes_aldia=Bytes_click*Clicks_aldia
MegaBytes_aldia=Bytes_aldia/1000000
MegaBytes_alanio=MegaBytes_aldia*365
GigaBytes_alanio=MegaBytes_alanio/1000
print("clicks al dia=",Clicks_aldia)
print("MegaBytes al dia",MegaBytes_aldia," al dia")
print("clicks :",GigaBytes_alanio,"GB al ano")
