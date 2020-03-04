<div id="horizon">

<header>

<div id="header">

<div id="gladbecksunset" title="Sunset over Gladbeck, North-Rhine Westfalia, Germany">

Rudy's <span>Delphi</span> Corner

</div>

</div>

</header>

<nav>

<div id="nav">

*   [Home](../index.html)
*   [Articles](../articles/index.html)
*   [Downloads](../downloads.html)
    *   [Free code](../programs/index.html)
    *   [All downloads](../downloads.html)
*   [Links](../links.html)
    *   [General](../links.html)
    *   [Blogs](../blogs.html)
*   [About](../personal.html)
    *   [Rudy](../personal.html)
    *   [Delphi](../delphi.html)
    *   [TeamB](../teamb.html)
    *   [Project JEDI](../jedi.html)
*   [Credits](../credits.html)

</div>

</nav>

<article>

<div id="main">

<div id="maintext">

<div id="maintextcontents">

<div id="sidebar">

#### See also

*   [Home](../index.html)
*   [Articles](../articles/index.html)
*   [Free code](../programs/index.html)
*   [Downloads](../downloads.html)

#### Links

*   [My Delphi links](../links.html)
*   [My blog links](../blogs.html)
*   [My blog](http://rvelthuis.blogspot.de/)

</div>

# Velthuis.Console unit

**An up-to-date version of this and other files can be found in my _Consoles_ project on [GitHub](https://github.com/rvelthuis/Consoles).**

I write a lot of console programs to test simple concepts, containing a few test routines and a few _Writeln_ commands. To me, this is much more convenient than having to write a VCL program where the output goes to a ListBox or a Memo.

The problem with the console windows in Delphi is, that they close immediately after they are finished. So most of my console programs contain a _Readln_ command as the last instruction in the program. Problem with _Readln_ is that it is buffered, i.e. it waits until the return key (or Ctrl+Z) is pressed. Any other key is simply displayed, but does not close the window.

To be able to wait for any key, I wrote a simple unit with a _ReadKey_ command, like in the old Turbo Pascal Crt unit. I added a _KeyPressed_ command, a _TextColor_ routine, and so the [Console unit](../zips/console.zip) was born. Now it emulates most of the functionality of the Crt unit. The single routines, constants and variables are discussed in the tables below. Everyone familiar with the Crt unit will recognize them immediately.

I tested the unit in Delphi 5 up to Delphi 2006\. It contains a few _$IFDEF_ clauses to make it compile in all of the Win32 versions in that range.

_**UPDATE**:_ I removed <var>SysUtils</var> from the implementation section. It turned out it was only used for the <var>Win32Platform</var> variable, which is queried in a few routines. I wrote my own routine to get the platform ID and so <var>SysUtils</var> is not needed anymore, which can considerably reduce the size of console programs. My [EchoC](echoc.html) utility was reduced by more than half its size.

## Installation

Copy the contents of the [zip file](../zips/console.zip) to a directory of your choice, and open the .dpr file in Delphi. If necessary, make sure the compilation target is Delphi Win32\. Build the program, and take care that the unit is compiled or copied to a directory in the compiler’s search path (typically to _$(BDS)\lib_ or _$(DELPHI)\lib_). Now you can use it from any console program you write. Note that you will have to recompile it for every Delphi version you have.

The program itself demonstrates a few of the capabilities of the unit. You are free to enhance it.

## Constants and variables

The unit contains the following constants and variables.

<table>

<tbody>

<tr>

<td class="source" colspan="2">**const**</td>

</tr>

<tr>

<td style="width: 40%;" class="source">  Black = 0;   Blue = 1;   Green = 2;   Cyan = 3;   Red = 4;   Magenta = 5;   Brown = 6;   LightGray = 7;   DarkGray = 8;   LightBlue = 9;   LightGreen = 10;   LightCyan = 11;   LightRed = 12;   LightMagenta = 13;   Yellow = 14;   White = 15;</td>

<td style="width: 60%;">Colour constants for TextColor and TextBackground.</td>

</tr>

<tr>

<td class="source">  Blink = 128;</td>

<td>Blink attribute, to be or-ed with one of the colours _Black..LightGray_ in TextBackground.</td>

</tr>

<tr>

<td class="source">  BW40 = 0;   CO40 = 1;   BW80 = 2;   CO80 = 3;   Mono = 7;   Font8x8 = 256;   C40 = CO40;   C80 = CO80;</td>

<td>Text mode constants for TextMode. Defined for compatibility only.</td>

</tr>

<tr>

<td class="source" colspan="2">**var**</td>

</tr>

<tr>

<td class="source">  CheckBreak: Boolean;</td>

<td>Controls user termination of an application using the console window.  

_Currently not in use._</td>

</tr>

<tr>

<td class="source">  LastMode: Word;</td>

<td>Each time TextMode is called, the current video mode is stored in LastMode. Also, LastMode is initialized at program startup to the then-active video mode.  

Currently not in use.</td>

</tr>

<tr>

<td class="source">  TextAttr: Byte;</td>

<td>Stores currently selected text attributes.</td>

</tr>

<tr>

<td class="source">  WindMin: Word;   WindMax: Word;</td>

<td>Store the screen coordinates of the current window. These variables are set by calls to the Window procedure.  

<var>WindMin</var> defines the upper left corner.  
<var>WindMax</var> defines the lower right corner.  

The X coordinate is stored in the low byte, and the Y coordinate is stored in the high byte. Note that these coordinates are zero-based.</td>

</tr>

</tbody>

</table>

## Functions and procedures

The unit implements the following functions and procedures. Coordinates are all 1-based.

<table>

<tbody>

<tr>

<td style="width: 40%;" class="source">**procedure** ClrEol;</td>

<td>Clears all the characters from the cursor position to the end of the line, in the current background colour.</td>

</tr>

<tr>

<td class="source">**procedure** ClrScr;</td>

<td>Clears the screen or window in the currently set background colour and returns the cursor to the upper left corner.</td>

</tr>

<tr>

<td class="source">**procedure** Delay(Millisecs: Integer);</td>

<td>Delays a specified number of milliseconds.</td>

</tr>

<tr>

<td class="source">**procedure** DelLine;</td>

<td>Deletes the line containing the cursor.</td>

</tr>

<tr>

<td class="source">**procedure** GotoXY(X, Y: Smallint);</td>

<td>Moves the cursor to the given coordinates within the virtual screen.</td>

</tr>

<tr>

<td class="source">**procedure** HighVideo;</td>

<td>Selects high-intensity characters.</td>

</tr>

<tr>

<td class="source">**procedure** InsLine;</td>

<td>Inserts an empty line at the cursor position.</td>

</tr>

<tr>

<td class="source">**function** KeyPressed: Boolean;</td>

<td>Determines if a key has been pressed on the keyboard.</td>

</tr>

<tr>

<td class="source">**procedure** LowVideo;</td>

<td>Selects low-intensity characters.</td>

</tr>

<tr>

<td class="source">**procedure** NormVideo;</td>

<td>Selects the original text attribute read from the cursor location at startup.</td>

</tr>

<tr>

<td class="source">**procedure** NoSound;</td>

<td>Turns off the computer’s internal speaker.</td>

</tr>

<tr>

<td class="source">**function** ReadKey: Char;</td>

<td>Reads a character from the keyboard. If the key is an extended key, ReadKey returns _#0_. A subsequent call of ReadKey will return a Char with the ordinal of the key code.</td>

</tr>

<tr>

<td class="source">**procedure** Sound(Frequency: Smallint);</td>

<td>Sounds a note on the internal speaker with the given frequency. Frequency should have a value in the range _37..32767_  

On Windows NT, 2000 or XP, the note will not sound indefinitely. A subsequent call to Delay is necessary to make the note sound at all.</td>

</tr>

<tr>

<td class="source">**procedure** Beep(Frequency: Smallint;   Duration: Integer);</td>

<td>A combination of `Sound(Frequency); Delay(Duration); NoSound;`. Especially on Windows NT, 2000 and XP, this is more convenient.</td>

</tr>

<tr>

<td class="source">**procedure** TextBackground(Color: Byte); **overload**;</td>

<td>Selects the background color.</td>

</tr>

<tr>

<td class="source">**function** TextBackground: Byte; **overload**;</td>

<td>Returns the background color.</td>

</tr>

<tr>

<td class="source">**procedure** TextColor(Color: Byte); **overload**;</td>

<td>Selects the foreground character color.</td>

</tr>

<tr>

<td class="source">**function** TextColor: Byte; **overload**;</td>

<td>Returns the foreground character color.</td>

</tr>

<tr>

<td class="source">**procedure** TextMode(Mode: Word);</td>

<td>Selects a specific text mode.  

In the current implementation, this does nothing.</td>

</tr>

<tr>

<td class="source">**function** WhereX: Integer;</td>

<td>Returns the X coordinate of the current cursor location.</td>

</tr>

<tr>

<td class="source">**function** WhereY: Integer;</td>

<td>Returns the Y coordinate of the current cursor location.</td>

</tr>

<tr>

<td class="source">**procedure** Window(Left, Top,   Right, Bottom: Integer);</td>

<td>Defines a text window on the screen. All subsequent output will go to this window. To reset the window to the full screen buffer, call Window with a zero or negative Left parameter.</td>

</tr>

</tbody>

</table>

## Notes

### Window

On most console windows, the buffer for the console window can exceed the window, both in width and in height. That is why _Window_ is not restricted to the screen. It can take the size of the entire buffer. This will of course require scrolling with the scroll bars, and may not be desired. That is why I supplied the functions _ScreenWidth, ScreenHeight, BufferWidth_ and _BufferHeight_, to make it easy to calculate the window you want to set.

As long as a window is set that does not span the entire buffer, internal routines are used to display text, i.e. _Writeln_ and friends will write via those routines. To reset the window to the entire buffer, you can either set _Window(1, 1, BufferWidth, BufferHeight)_, or you can simply specify a first parameter of zero or below, e.g. _Window(0, 0, 0, 0)_.

The internal routines will treat the characters _#8_ (backspace), _#9_ (tab), _#10_ (line feed), _#12_ (form feed) and _#13_ (carriage return) as special control characters. The original Crt unit does not handle _#9_ and _#12_ like that, if a window is set.

### Sound, Delay, NoSound

on Windows NT, 2000 and XP, it is not so easy to turn on the internal speaker with _Sound_ and let it run until you stop it with _NoSound_. Instead, I use the _Windows.Beep_ function.

To make older example code run, I made two versions of Sound. One expects a frequency and a duration, and works like _Windows.Beep_. The other works more or less like in Turbo Pascal. You start by calling _Sound(Frequency);_. Because such calls are usually followed by a call to _Delay_, I actually only made _Sound_ store the frequency and set a flag. _Delay_, if it sees the flag is set, now has all information to call _Windows.Beep_, which it does, and then resets the flag. So while it may look as if

<table class="highlighttable">

<tbody>

<tr>

<td class="linenos">

<div class="linenodiv">

<pre>123
124
125</pre>

</div>

</td>

<td class="code">

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">Sound</span><span class="p">(</span><span class="mi">400</span><span class="p">)</span><span class="o">;</span>
<span class="n">Delay</span><span class="p">(</span><span class="mi">200</span><span class="p">)</span><span class="o">;</span>
<span class="n">NoSound</span><span class="o">;</span>
</pre>

</div>

</td>

</tr>

</tbody>

</table>

actually first starts the speaker, then waits for 200 milliseconds and then stops the speaker again, in fact _Sound_ only stores the value 400, and sets the _ssPending_ flag. The speaker is not started yet. But _Delay_ now sees the flag, reads the value 400, and together with the duration of 200, it can call

<table class="highlighttable">

<tbody>

<tr>

<td class="linenos">

<div class="linenodiv">

<pre>47</pre>

</div>

</td>

<td class="code">

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">Windows</span><span class="o">.</span><span class="n">Beep</span><span class="p">(</span><span class="mi">400</span><span class="o">,</span> <span class="mi">200</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

</td>

</tr>

</tbody>

</table>

now. _NoSound_ simply does nothing, in this case.

On Windows 95, 98 and ME, the routines directly access the ports, so _Sound_ does actually start the speaker, _Delay_ only waits, and _NoSound_ turns the speaker off again.

**Update**: I turned the routines _Sound_, _NoSound_ and _Delay_ into procedural variables, and set these according to the OS. This way, the routines don’t have to check for the OS anymore. Only the startup of the unit will do that. I had to rename _Sound(Frequency, Duration)_ to _Beep_, since procedural variables can of course not be overloaded.

### TextMode

These days, I don’t think it makes much sense to define and use text modes like 80×25 Mono or 40×25 mono or colour. So currently, <var>TextMode</var> simply does nothing.

## Legalese

_The Console unit ([console.zip](../zips/console.zip)) is freeware. All rights are reserved. Its code is provided as is, expressly without a warranty of any kind. You use it at your own risk._

I hope this code is useful to you. If you use some of it, please credit me. If you modify or improve the unit, please send me the modifications.

I may improve or enhance the unit myself, and I will try to post changes here. But this is not a promise. Please don’t request features.

_Rudy Velthuis_

<div class="disclaimer">

### Standard Disclaimer for External Links

These links are being provided as a convenience and for informational purposes only; they do not constitute an endorsement or an approval of any of the products, services or opinions of the corporation or organization or individual. I bear no responsibility for the accuracy, legality or content of the external site or for that of subsequent links. Contact the external site for answers to questions regarding its content.

#### Disclaimer and Copyright

The coding examples presented here are for illustration purposes only. The author takes no responsibility for end-user use. All content herein is copyrighted by Rudy Velthuis, and may not be reproduced in any form without the author's permission. Source code written by Rudy Velthuis presented as download is subject to the license in the files.

</div>

</div>

<footer>

<div id="footer">

<div id="validators">[![Valid HTML 5!](../images/valid-html5.png)](http://validator.w3.org/check?uri=referer) [ ![Valid CSS!](../images/valid-css.png)](http://jigsaw.w3.org/css-validator/)   <script>//<![CDATA[ w3counter(25496); //]]></script> 

<noscript>

[![W3Counter](https://www.w3counter.com/tracker.php?id=25496)](http://www.w3counter.com)

</noscript>

</div>

</div>

</footer>

</div>

<div id="copyright">

![TeamB logo](../images/teamb-logo.png "TeamB logo")

[![Embarcadero MVP for Delphi](../images/MVP_logo_Delphi_100x100_V3.jpg "MVP")](http://www.embarcadero.com/products/rad-studio)

<span id="copy-p" class="nowrap">Copyright © 2014</span> <span class="nowrap">by Rudy Velthuis</span>

<span id="date-p" class="nowrap"></span>

</div>

</div>

</article>

</div>