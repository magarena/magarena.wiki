## Translators
### Creating a new translation
1. Open the the Preferences dialog from the Settings menu.
2. On the General tab, click the button next to the User Interface language setting.
3. From the popup menu, click _New Translation_.
4. Enter the name of the translation file, for example _français_.
5. Magarena will create a file, ``français.txt`` in the ``Magarena\translations`` folder and ask the operating system to open it using the default text editor.

## Developers
For the translation mechanism to work it requires following a simple convention for each class as described below (commit [5b48046](https://github.com/magarena/magarena/commit/5b48046210e606cd94729ba6e62583267d9be631) demonstrates the process).

1. Replace string concatenation (ie. using +) with the placeholder format - ``String.format(<string>, <args>..)``. This is generally considered good practice anyway and produces more readable code.
2. Move inline strings to a ``static final`` constant with a name beginning with ``_S``. I use ``_S1, _S2, ..._Sn``, attaching no meaning to the constant name since my IDE (Netbeans) lets me easily see the value by moving the cursor over a ``_S`` reference. I would imagine this would also be the case for other IDE's like Eclipse. However, you can use meaningful names if you wish just as long as they start with ``_S``.
3. Use ``UiString.get(???)`` or ``UiString.get(???, <args>..)`` in place of the inline string, where ``???`` is the equivalent ``_S`` reference.
4. Where appropriate use the ``@StringContext`` annotation to better convey the meaning of a string to the translator. This will appear as a comment in the translation file.

_Example_ 
```java
 // translatable strings
private static final String _S1 = "Deck";
@StringContext(eg="Memnite is illegal in Standard.")
private static final String _S2 ="<html>%s <b>%s</b> in %s.</html>";
@StringContext(eg="Illegal deck size for Vintage.")
private static final String _S3 = "Illegal deck size for %s.";
private static final String _S4 = "A minimum of %d cards is required.";
```
