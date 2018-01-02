Welcome to the NKCEmu wiki!

Here is a very simple, first explanation how NKCEmu works and which dependencies are needed.
Currently it exists in german only.

Parameter kennt der Emulator folgende:
usage:  ./nkcemu -s -l -i -h -mn -fn -xfilename -bfilename

Werte für Parameter immer direkt an den Parameter hängen (ohne Space).
Per default startet der Emulator im Fullscreen. Ich empfehle, ihn fürs erste Rumspielen so 
aufzurufen (direkt aus dem Hauptverzeichnis):

./nkcemu -bresources/full.bin -w


Das Image ist das, welches das Grundprogramm, GOSI, Basic und den Assembler/
Disassembler enthält. An den üblichen Adressen :-)

Wenn der Emu läuft, gibt es folgende Funktionstasten:

F1 Fullscreen und zurück (Achtung! Kann je nach Desktop die Anordnung von Fenstern/
Widgets/Icons zerwürfeln)

F2 Rewind tape (wenn mit File für die Cas-Emu gestartet wurde)

F10 Grab/Ungrab Input

F12 Hardware-Reset