# Web-Interfaces

## HelloWorld
Das Web-Interface **HelloWorld** zeigt den Text "Hello World!" und eignet sich für Tests.

Einbindung: ```#include <Mintrix/Webpage_HelloWorld.h>```
Variable: ```WebPage::helloworld```

[[/images/web-interfaces/web-interfaces_HelloWorld.png|Screenshot von HelloWorld]]

_HelloWorld verfügt über keine Schlüssel-Wert-Paare._

## BigButton
Das Web-Interface BigButton besteht aus einem großen Knopf.

Einbindung: ```#include <Mintrix/Webpage_BigButton.h>```
Variable: ```WebPage::bigbutton```

[[/images/web-interfaces/web-interfaces_BigButton.png|Screenshot von BigButton]]

_BigButton verfügt über keine Schlüssel-Wert-Paare._

## PixelButtons
Das Web-Interface **PixelButtons** besteht aus fünf Knöpfen in den Farben schwarz, weiß, rot, grün und blau.

Einbindung: ```#include <Mintrix/Webpage_PixelButtons.h>```
Variable: ```WebPage::pixelbuttons```

[[/images/web-interfaces/web-interfaces_PixelButtons.png|Screenshot von PixelButtons]]

| Schlüssel | Beschreibung |
|-|-|
| btn | Liefert die Farbe der gedrückten Taste. <ul><li>black</li><li>white</li><li>red</li><li>green</li><li>blue</li></ul> |
| short | Liefert ein Zeichen das die gedrückte Taste beschreibt. <ul><li>schwarz: 0</li><li>weiß: 1</li><li>rot: r</li><li>grün: g</li><li>blau: b</li></ul> |

## GameControl
Das Web-Interface **GameControl** besteht aus fünf Knöpfen. Die vier äußeren Knöpfe könnten als Steuertasten und der mittlere Knopf als Aktionstaste aufgefasst werden.

Einbindung: ```#include <Mintrix/Webpage_GameControl.h>```
Variable: ```WebPage::gamecontrol```

[[/images/web-interfaces/web-interfaces_GameControl.png|Screenshot von GameControl]]

| Schlüssel | Beschreibung |
|-|-|
| btn | Liefert einen Buchstaben, der die gedrückte Taste beschreibt. <ul><li>oben: u</li><li>rechts: r</li><li>unten: d</li><li>links: l</li><li>mitte: c</li></ul> |

## TextInput
Das Web-Interface **TextInput** besteht aus einem Textfeld und einem Knopf zum absenden des Textfeldinhalts.

Einbindung: ```#include <Mintrix/Webpage_TextInput.h>```
Variable: ```WebPage::textinput```

[[/images/web-interfaces/web-interfaces_TextInput.png|Screenshot von TextInput]]

| Schlüssel | Beschreibung |
|-|-|
| text | Liefert den abgesandten Text. |

## Keyboard
Das Web-Interface **Keyboard** zeigt eine Tastatur, mit der man Texte (A-Z, 0-9, Leerzeichen) absenden kann.

Einbindung: ```#include <Mintrix/Webpage_Keyboard.h>```
Variable: ```WebPage::keyboard```

[[/images/web-interfaces/web-interfaces_Keyboard.png|Screenshot von Keyboard]]

| Schlüssel | Beschreibung |
|-|-|
| text | Liefert den abgesandten Text. |
