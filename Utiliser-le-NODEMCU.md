> [!DOCUMENTATION]
> - Micropython sur NODEMCU : https://docs.micropython.org/en/latest/esp8266/tutorial/intro.html
> - Tutoriel pour installer micropython sur le **nodemcu** avec Thonny : https://www.youtube.com/watch?v=fmgQ8Dcg9uM
> - Extension* PyCharm* : https://zestedesavoir.com/billets/3703/configurer-pycharm-pour-micropython-sous-linux/
> - Socket sur *Micropython* : https://docs.micropython.org/en/latest/esp8266/tutorial/network_tcp.html
> - Toute la **Documentation Micropython** : https://docs.micropython.org/en/latest/index.html



## Utilisation
Le NODEMCU est compatible avec Micropython, ce qui est beaucoup mieux qu'avec le langage Arduino de base.

### Sur LINUX
- Pour install *Micropython* sur le NodeMCU il faut tout d'abord ajouter son utilisateur au groupe `dialout` sur **Debian/Ubutnu**.
```sh
sudo usermod -a -G dialout <username>
```
- Sur **Manjaro** le groupe `dialout` n'existe pas, c'est le groupe `uucp` qu'il faudra utiliser.
```sh
sudo usermod -a -G uucp $USER
```

> [!INFO]
> Les groupes `dialout` et `uucp` contrôlent l'accès aux ports *tty* sur Linux, c'est pour cela qu'il faut ajouter l'utlisateur linux à ce groupe pour y avoir accès.

- Enfin on peut se rendre sur la partie  Windows pour la suite du tutoriel.

### Sur Windows



## Utilitaires 

### Connexion au Wifi
```python
def do_connect():
    import network
    wlan = network.WLAN(network.STA_IF)
    ap = network.WLAN(network.AP_IF)
    ap.active(False)
    wlan.active(True)
    if not wlan.isconnected():
        print('connecting to network...')
        wlan.connect('ssid', 'pass')
        while not wlan.isconnected():
            pass
    print('network config:', wlan.ifconfig())
```

### Utiliser le DHT11
- Pour faire marcher ce capteur en Python on doit utiliser des Try, Except car sinon cela ne marche pas, la facontion `d.measure()` renvoie l'erreur `OSError:` :
```python
import dht  
import machine  

d = dht.DHT11(machine.Pin(4))  //Ici le GPIO 4 correspond à D2**

while True:  
	try:  
		d.measure()  
		print(d.temperature())  
	except OSError:  
		print("Oops! this crash...")
```
> [!HINT]
> On peut ne faire qu'une seul itération de `d.measure()` pour que le capteur soit activé.

### Utiliser le capteur de pluie


### Documentation des GPIO
![NodeMCUv3 0-pinout](https://user-images.githubusercontent.com/71769881/205507591-d9965c70-caa0-473c-bccc-335e89334ad5.jpg)
