*

**--> NOTE THAT THIS INFORMATION IS OUT OF DATE (2017-10-24) <--**

*

Here are some notes about noVNC keyboard event handling.

### Keyboard Events Across Browsers 

The following table is a list of keyboard events across different
browsers in the order that they happen for different keyboard
input/actions. This assumes that in keyDown, special keys have their
default action stopped and are prevented from bubbling (this stops the
keyPress event in Webkit and IE9).

<table>
    <tr>
        <td>
            Input<br>Action
        </td>
        <td>
            Webkit (Chrome/Safari)
        </td>
        <td>
            Firefox 4.0 (and 3.6)
        </td>
        <td>
            Opera 11
        </td>
        <td>
            IE 9
        </td>
    </tr>
    <tr>
        <td nowrap>
            's'
        </td>
        <td nowrap>
            D:  83 /   0 /  83 <br>
            P: 115 / 115 / 115 <br>
            U:  83 /   0 /  83 <br>
        </td>
        <td nowrap>
            D:  83 /   0 /  83 <br>
            P:   0 / 115 / 115 <br>
            U:  83 /   0 /  83 <br>
        </td>
        <td nowrap>
            D:  83 /   u /  83 <br>
            P: 115 /   u / 115 <br>
            U:  83 /   u /  83 <br>
        </td>
        <td nowrap>
            D:  83 /   u /   u <br>
            P: 115 /   u /   u <br>
            U:  83 /   u /   u <br>
        </td>
    </tr>
    <tr>
        <td nowrap>
            F4
        </td>
        <td nowrap>
            D: 115 /   0 / 115 <br>
            P: --------------- <br>
            U: 115 /   0 / 115 <br>
        </td>
        <td nowrap>
            D: 115 /   0 / 115 <br>
            P: 115 /   0 /   0 <br>
            U: 115 /   0 / 115 <br>
        </td>
        <td nowrap>
            D: 115 /   u / 115 <br>
            P: 115 /   u /   0 <br>
            U: 115 /   u / 115 <br>
        </td>
        <td nowrap>
            D: 115 /   u /   u <br>
            P: --------------- <br>
            U: 115 /   u /   u <br>
        </td>
    </tr>
    <tr>
        <td nowrap>
            Ctrl-C
        </td>
        <td nowrap>
            D:  17 /   0 /  17 <br>
            D:  67 /   0 /  67 <br>
            P: --------------- <br>
            U:  67 /   0 /  67 <br>
            U:  17 /   0 /  17 <br>
        </td>
        <td nowrap>
            D:  17 /   0 /  17 <br>
            D:  67 /   0 /  67 <br>
            P:   0 /  99 /  99 <br>
            U:  67 /   0 /  67 <br>
            U:  17 /   0 /  17 <br>
        </td>
        <td nowrap>
            D:  17 /   u /  17 <br>
            D:  67 /   u /  67 <br>
            P:  99 /   u /  99 <br>
            U:  67 /   u /  67 <br>
            U:  17 /   u /  17 <br>
        </td>
        <td nowrap>
            D:  17 /   u /   u <br>
            D:  67 /   u /  67 <br>
            P: --------------- <br>
            U:  67 /   u /  67 <br>
            U:  17 /   u /  17 <br>
        </td>
    </tr>
</table>

Legend:

    D:    = keyDown event
    P:    = keyPress event
    U:    = keyUp event
    k/c/w = keyCode / charCode / which
    u     = undefined value


### Useful browser keyboard event links:

* [W3 Legacy Keyboard Event Properties](http://dev.w3.org/2006/webapi/DOM-Level-3-Events/html/Note-KeyProps.html).
* [Javascript Madness: Keyboard Events](http://unixpapa.com/js/key.html)


### Simple Keyboard Events Test

Using the noVNC tests/input.html page, type the following key
combinations:

    's'
    F4
    Ctrl-C
    '-'
    Insert

This should result in the following in the messages box (less the
blank lines). The values in parens can vary between browsers, but the
keysym values should be identical.

    1: keyPress down keysym: 115 (key: 0, char: 115, which: 115)
    2: keyPress  up  keysym: 115 (key: 83, char: 0, which: 83)

    3: keyPress down keysym: 65473 (key: 115, char: 0, which: 115)
    4: keyPress  up  keysym: 65473 (key: 115, char: 0, which: 115)

    5: keyPress down keysym: 65507 (key: 17, char: 0, which: 17)
    6: keyPress down keysym: 99 (key: 67, char: 0, which: 67)
    7: keyPress  up  keysym: 99 (key: 67, char: 0, which: 67)
    8: keyPress  up  keysym: 65507 (key: 17, char: 0, which: 17)

    9: keyPress down keysym: 45 (key: 0, char: 45, which: 45)
    10: keyPress  up  keysym: 45 (key: 109, char: 0, which: 109)

    11: keyPress down keysym: 65379 (key: 45, char: 0, which: 45)
    12: keyPress  up  keysym: 65379 (key: 45, char: 0, which: 45)


In the same test page, type the following key combinations. There
should not be any default browser reponse to them. For example, Ctrl-W
should not close the tab and Alt-F should not activate a browser menu.

    Ctrl-W
    Alt-F

The resulting messages output should look like this:

    13: keyPress down keysym: 65507 (key: 17, char: 0, which: 17)
    14: keyPress down keysym: 119 (key: 87, char: 0, which: 87)
    15: keyPress  up  keysym: 119 (key: 87, char: 0, which: 87)
    16: keyPress  up  keysym: 65507 (key: 17, char: 0, which: 17)
    17: keyPress down keysym: 65513 (key: 18, char: 0, which: 18)
    18: keyPress down keysym: 102 (key: 70, char: 0, which: 70)
    19: keyPress  up  keysym: 102 (key: 70, char: 0, which: 70)
    20: keyPress  up  keysym: 65513 (key: 18, char: 0, which: 18)

All Ctrl key combinations should be properly suppressed across all
browsers and operating systems. In Opera, the Alt key combinations
cannot be properly suppressed. In Windows, all browsers seem to have
trouble properly suppressing Alt key combinations. Chrome is best with
a beep sound, other browsers open a Window.


## Weird Key Events
### Key Modifiers
Modifier keys such as SHIFT, CTRL, ALT and ALTGR are special keys to modify characters associated with normal keys. Modifier keys also generates key events themselves, but some of them are not what is expected depending on browsers.

#### FireFox 16 for Windows
ALT keyup events may be lost. When you hit the **ALT** and **a** keys, you will lose the ALT keyup event.

        keydown  keyCode=18        which=18        charCode=0        
        keydown  keyCode=65  (A)   which=65  (A)   charCode=0        
        keypress keyCode=0         which=97  (a)   charCode=97 (a)  
        keyup    keyCode=65  (A)   which=65  (A)   charCode=0

This problem won't happen with FireFox 16 for Linux.

        keydown  keyCode=18        which=18        charCode=0        
        keydown  keyCode=65  (A)   which=65  (A)   charCode=0        
        keypress keyCode=0         which=97  (a)   charCode=97  (a)  
        keyup    keyCode=65  (A)   which=65  (A)   charCode=0        
        keyup    keyCode=18        which=18        charCode=0

#### FireFox 15
When you hit the **CTRL** key, you will get a keyup event for the key whose ctrlKey attribute is "true", which is expected to be "false." This doesn't happen on FireFox 14 or 16.

        keydown  keyCode=17        which=17        charCode=0        
                 shiftKey=false ctrlKey=true  altKey=false metaKey=false
        keyup    keyCode=17        which=17        charCode=0        
                 shiftKey=false ctrlKey=true  altKey=false metaKey=false

FireFox 16 works fine like:

        keydown  keyCode=17        which=17        charCode=0        
                 shiftKey=false ctrlKey=true  altKey=false metaKey=false
        keyup    keyCode=17        which=17        charCode=0        
                 shiftKey=false ctrlKey=false altKey=false metaKey=false

#### FireFox 16 for Windows
Most web browsers emulate ALTGR key to generate CTRL and ALT key events instead of generating a native ALTGR key event, which only Firefox 15 or later for linux supports at the day of Nov 6th 2012.

When you hit the **ALTGR** and **q** keys to input **@** on a German keyboard, you will lose the keyup event for the ALT key, whose keyCode is 18. FireFox 17 also has the same problem.

      keydown  keyCode=17        which=17        charCode=0        
      keydown  keyCode=18        which=18        charCode=0        
      keydown  keyCode=81  (Q)   which=81  (Q)   charCode=0        
      keypress keyCode=0         which=64  (@)   charCode=64  (@)  
      keyup    keyCode=81  (Q)   which=81  (Q)   charCode=0        
      keyup    keyCode=17        which=17        charCode=0

#### Internet Explorer 9
Even IE9 sometimes loses ALT keyup events.
When you hit the **ALT** and **b** keys, and you will get:

        keydown  keyCode=18        which=undefined charCode=undefined
        keydown  keyCode=66  (B)   which=undefined charCode=undefined
        keyup    keyCode=66  (B)   which=undefined charCode=undefined

Hitting an ALTGR key generates CTRL and ALT key events. The point is the keyup event for CTRL is fired before that for ALT.

        keydown  keyCode=17        which=undefined charCode=undefined
        keydown  keyCode=18        which=undefined charCode=undefined
        keyup    keyCode=17        which=undefined charCode=undefined
        keyup    keyCode=18        which=undefined charCode=undefined

#### Opera 12.02 for Windows
When you hit the **ALTGR** and **q** keys to generate CTRL and ALT key events:
* you will lose the keyup event for CTRL
* you will get two keypress events and the second one is what you need

        keydown  keyCode=17        which=17        charCode=undefined
        keydown  keyCode=18        which=18        charCode=undefined
        keydown  keyCode=81  (Q)   which=81  (Q)   charCode=undefined
        keypress keyCode=113 (q)   which=113 (q)   charCode=undefined
        keypress keyCode=64  (@)   which=64  (@)   charCode=undefined
        keyup    keyCode=81  (Q)   which=81  (Q)   charCode=undefined
        keyup    keyCode=18        which=18        charCode=undefined

#### Chrome 20.0 for Linux
The ALRGR key generates broken events. When you hit the **ALTGR** and **q** keys, the following events will be generated. This version seems to have a bug.

        keydown  keyCode=0         which=0         charCode=0        
        keydown  keyCode=229       which=229       charCode=0        
        keyup    keyCode=229       which=229       charCode=0        
        keyup    keyCode=0         which=0         charCode=0

#### Chrome 23.0 for Linux
The ALRGR key works as a modifier but it won't generate its own keyCode. When you hit the **ALTGR** and **q** keys, the following events will be generated. The keyCode of the **q** key is also twisted.

        keydown  keyCode=0         which=0         charCode=0        
        keydown  keyCode=50  (2)   which=50  (2)   charCode=0        
        keypress keyCode=64  (@)   which=64  (@)   charCode=64  (@)  
        keyup    keyCode=50  (2)   which=50  (2)   charCode=0        
        keyup    keyCode=0         which=0         charCode=0

#### Chrome 22.0 for Windows
This version works fine with the ALTGR key. When you hit the **ALTGR** and **q** keys, the following events will be generated.

        keydown  keyCode=17        which=17        charCode=0        
        keydown  keyCode=18        which=18        charCode=0        
        keydown  keyCode=81  (Q)   which=81  (Q)   charCode=0        
        keypress keyCode=64  (@)   which=64  (@)   charCode=64  (@)      
        keyup    keyCode=81  (Q)   which=81  (Q)   charCode=0        
        keyup    keyCode=18        which=18        charCode=0        
        keyup    keyCode=17        which=17        charCode=0

#### Opera 12.10 for Linux
The ALRGR key works as a modifier but it won't generate its own keyCode. When you hit the **ALTGR** and **q** keys, the following events will be generated. This behavior is similar to that of Chrome.

        keydown  keyCode=0         which=0         charCode=0        
        keydown  keyCode=81  (Q)   which=81  (Q)   charCode=0        
        keypress keyCode=64  (@)   which=64  (@)   charCode=64  (@)  
        keyup    keyCode=81  (Q)   which=81  (Q)   charCode=0    
        keyup    keyCode=0         which=0         charCode=0


### Auto Repeated Key events
Holding a key pressed will generate the same key event repeatedly. All browsers except Opera repeat the keydown and keypress events while Opera only repeats the keypress event.

#### Firefox
      keydown  keyCode=65  (A)   which=65  (A)   charCode=0
      keypress keyCode=0         which=97  (a)   charCode=97  (a)
      keydown  keyCode=65  (A)   which=65  (A)   charCode=0
      keypress keyCode=0         which=97  (a)   charCode=97  (a)
      keydown  keyCode=65  (A)   which=65  (A)   charCode=0
      keypress keyCode=0         which=97  (a)   charCode=97  (a)
      keyup    keyCode=65  (A)   which=65  (A)   charCode=0

#### IE9
      keydown  keyCode=65  (A)   which=undefined charCode=undefined
      keypress keyCode=97  (a)   which=undefined charCode=undefined
      keydown  keyCode=65  (A)   which=undefined charCode=undefined
      keypress keyCode=97  (a)   which=undefined charCode=undefined
      keydown  keyCode=65  (A)   which=undefined charCode=undefined
      keypress keyCode=97  (a)   which=undefined charCode=undefined
      keyup    keyCode=65  (A)   which=undefined charCode=undefined

#### Chrome
      keydown  keyCode=65  (A)   which=65  (A)   charCode=0
      keypress keyCode=97  (a)   which=97  (a)   charCode=97  (a)
      keydown  keyCode=65  (A)   which=65  (A)   charCode=0
      keypress keyCode=97  (a)   which=97  (a)   charCode=97  (a)
      keydown  keyCode=65  (A)   which=65  (A)   charCode=0
      keypress keyCode=97  (a)   which=97  (a)   charCode=97  (a)
      keyup    keyCode=65  (A)   which=65  (A)   charCode=0

#### Opera
      keydown  keyCode=65  (A)   which=65  (A)   charCode=undefined
      keypress keyCode=97  (a)   which=97  (a)   charCode=undefined
      keypress keyCode=97  (a)   which=97  (a)   charCode=undefined
      keypress keyCode=97  (a)   which=97  (a)   charCode=undefined
      keypress keyCode=97  (a)   which=97  (a)   charCode=undefined
      keypress keyCode=97  (a)   which=97  (a)   charCode=undefined
      keyup    keyCode=65  (A)   which=65  (A)   charCode=undefined


### US Keyboard
[Ctrl + Shift + **2**] may not generate right key events for the **2** key in some conditions.

#### IE 9 / Firefox 17 for Windows / Chrome 23 for Windows / Chrome 12.12
Hitting the **2** key may not generate any key events.

      keydown  keyCode=17        which=17        charCode=0
      keydown  keyCode=16        which=16        charCode=0
      keyup    keyCode=16        which=16        charCode=0
      keyup    keyCode=17        which=17        charCode=0

#### Firefox 17 for Linux / Chrome 22 for Linux
Hitting the **2** key may generate Shift up and Shift down key events.

      keydown  keyCode=17        which=17        charCode=0        
      keydown  keyCode=16        which=16        charCode=0        
      keyup    keyCode=16        which=16        charCode=0        
      keydown  keyCode=16        which=16        charCode=0        
      keyup    keyCode=16        which=16        charCode=0        
      keyup    keyCode=17        which=17        charCode=0



### German Keyboard
When you hit the **^** key twice, your browser won't generate a keypress event at the first try, and two keypress events will be fired on the second try. Hitting " **~** " and " **`** " also show the same behavior. The keyCodes are various depending on browsers. This will also happens with other European keyboards.

#### FireFox 15 for Windows
      keydown  keyCode=160
      keyup    keyCode=160

      keydown  keyCode=160
      keypress charCode=94 (^)
      keypress charCode=94 (^)
      keyup    keyCode=160

#### Internet Explorer 9
      keydown  keyCode=220
      keyup    keyCode=220

      keydown  keyCode=220
      keypress keyCode=94 (^)
      keypress keyCode=94 (^)
      keyup    keyCode=220

#### Chrome 21 for Windows
      keydown  keyCode=220
      keyup    keyCode=220

      keydown  keyCode=220
      keypress charCode=94 (^)
      keypress charCode=94 (^)
      keyup    keyCode=220

#### Opera 12.02 for Windows
      keydown  keyCode=54 (6)
      keyup    keyCode=54 (6)

      keydown  keyCode=54 (6)
      keypress keyCode=94 (^)
      keypress keyCode=94 (^)
      keyup    keyCode=54 (6)

If you want to input characters with diacritics such as ê,õ through browsers with European keyboards, you need to use the space key.
You have to type the ' **^** ' key, the space key, and then the ' **e** ' key if you want to input ê.

#### Internet Explorer 9
      keydown  keyCode=160       which=160       charCode=0         
      keyup    keyCode=160       which=160       charCode=0        
      keydown  keyCode=32  ( )   which=32  ( )   charCode=0        
      keypress keyCode=0         which=94  (^)   charCode=94  (^)
      keyup    keyCode=32  ( )   which=32  ( )   charCode=0      
      keydown  keyCode=69  (E)   which=69  (E)   charCode=0
      keypress keyCode=0         which=101 (e)   charCode=101 (e)  
      keyup    keyCode=69  (E)   which=69  (E)   charCode=0

When you are a Linux user, it is more serious.

#### FireFox 16 for Linux
When you hit the ' **^** ' key twice, the following events will be generated. There is no keypress events for ' **^** '. This version seems to have a serious bug.

      keyup    keyCode=0         which=0         charCode=0

      keydown  keyCode=0         which=0         charCode=0        
      keyup    keyCode=0         which=0         charCode=0

Hitting the ' **^** ' key followed by the space key won't fire proper key events either.

      keyup    keyCode=0         which=0         charCode=0   
     
      keydown  keyCode=32  ( )   which=32  ( )   charCode=0        
      keyup    keyCode=32  ( )   which=32  ( )   charCode=0

#### Chrome 20.0 for linux
When you hit the ' **^** ' key twice, you can get a keyCode for ' **^** '. Chrome 23.0 for Linux also shows the same behavior.

      keydown  keyCode=192       which=192       charCode=0
      keypress keyCode=94  (^)   which=94  (^)   charCode=94  (^)  
      keyup    keyCode=192       which=192       charCode=0

When you hit the tilde(~) key and the space key, it will also generate proper events.

      keydown  keyCode=132 ( )   which=32  ( )   charCode=0
      keypress keyCode=94  (^)   which=94  (^)   charCode=94  (^)  
      keyup    keyCode=132 ( )   which=32  ( )   charCode=0

#### Opera 12.10 for linux
When you hit the ' **^** ' key twice, you will get the following events. It is completely broken.

      keyup    keyCode=192       which=192       charCode=0        

      keydown  keyCode=231       which=231       charCode=0        
      keypress keyCode=94  (^)   which=94  (^)   charCode=94  (^)  
      keyup    keyCode=192       which=192       charCode=0


### Japanese Keyboard
#### Chrome 23.0 for linux
When you hit [ctrl + **^**] and [ctrl + 6], both of them will generate the same key events as follows:

      keydown  keyCode=17        which=17        charCode=0
      keydown  keyCode=54  (6)   which=54  (6)   charCode=0        
      keyup    keyCode=54  (6)   which=54  (6)   charCode=0        
      keyup    keyCode=17        which=17        charCode=0

Both [ctrl + **;**] and [ctrl + **:**] also generate the same events:

      keydown  keyCode=17        which=17        charCode=0
      keydown  keyCode=186       which=186       charCode=0        
      keyup    keyCode=186       which=186       charCode=0        
      keyup    keyCode=17        which=17        charCode=0

Both [ctrl + **@**] and [ctrl + 2] also generate the same events:

      keydown  keyCode=17        which=17        charCode=0
      keydown  keyCode=50  (2)   which=50  (2)   charCode=0        
      keyup    keyCode=50  (2)   which=50  (2)   charCode=0        
      keyup    keyCode=17        which=17        charCode=0


### IME　--- Input Method Editor
It is popular to use an IME to input non-alphabetical characters. It intercepts all key events to leave the events broken. If the IME gets activated, you may get **229** as a keyCode on any key strokes and there will be no keypress events.
#### IE9
When you hit the ' **a** ' key with the IME active, you may get these events:

      keydown  keyCode=229       which=undefined charCode=undefined
      keyup    keyCode=65  (A)   which=undefined charCode=undefined



