Имена

# **Обязательно**:

1. Используйте правильные английские слова для идентификаторов, названий классов, методов. Давайте имена в соответствии с назначением идентификатора, а не типом. Не сокращайте слова (кроме общеизвестных сокращений типа UI)

2. Используйте Pascal и Camel стили для именования:

<table>
  <tr>
    <td>IDENTIFIER</td>
    <td>CASE</td>
    <td>EXAMPLE</td>
  </tr>
  <tr>
    <td>Class</td>
    <td>Pascal</td>
    <td>AppDomain</td>
  </tr>
  <tr>
    <td>Enum type</td>
    <td>Pascal</td>
    <td>ErrorLevel</td>
  </tr>
  <tr>
    <td>Enum values</td>
    <td>Pascal</td>
    <td>FatalError</td>
  </tr>
  <tr>
    <td>Event</td>
    <td>Pascal</td>
    <td>ValueChange</td>
  </tr>
  <tr>
    <td>Exception class</td>
    <td>Pascal</td>
    <td>WebException</td>
  </tr>
  <tr>
    <td>Field</td>
    <td>camel</td>
    <td>listItem</td>
  </tr>
  <tr>
    <td>Const Field</td>
    <td>camel</td>
    <td>maximumItems</td>
  </tr>
  <tr>
    <td>Read-only Static Field</td>
    <td>camel</td>
    <td>redValue</td>
  </tr>
  <tr>
    <td>Interface</td>
    <td>Pascal</td>
    <td>IDisposable</td>
  </tr>
  <tr>
    <td>Method</td>
    <td>Pascal</td>
    <td>ToString</td>
  </tr>
  <tr>
    <td>Namespace</td>
    <td>Pascal</td>
    <td>System.Drawing</td>
  </tr>
  <tr>
    <td>Parameter</td>
    <td>camel</td>
    <td>typeName</td>
  </tr>
  <tr>
    <td>Property</td>
    <td>Pascal</td>
    <td>BackColor</td>
  </tr>
</table>


## С аббревиатурами:

<table>
  <tr>
    <td>CAMEL CASING</td>
    <td>PASCAL CASING</td>
  </tr>
  <tr>
    <td>newImage</td>
    <td>NewImage</td>
  </tr>
  <tr>
    <td>uiEntry</td>
    <td>UIEntry</td>
  </tr>
  <tr>
    <td>pmsMR</td>
    <td>PmsMR</td>
  </tr>
</table>


3. Не добавляйте префиксы, идентифицирующие тип, не используйте венгерскую нотацию. Не добавляйте префиксы к полям – данным классов и структур.

4. Не используйте идентификаторы, отличающиеся лишь регистром символов (например MySomething и MySomeThing)

5. Не используйте подчеркивания _ в именах

6. Интерфейсы должны начинаться с префикса I. Используйте существительное, словосочетание с существительным или прилагательное (IComponent, ICustomAttributeProvider, IPersistable)

7. Не добавляйте суффикс Enum к имени этого типа. Используйте единственное число для имени enum (кроме битовых полей).

8. Имена исходных файлов должны быть в стиле Pascal, без подчеркиваний. Не должно быть имен, отличающихся лишь регистром. Имя исходного файла должно совпадать с именем основного класса. В каждом исходном файле должен быть только один класс (за исключением дополнительных, вспомогательных) 

9. Константы пишутся большими буквами, составные слова именования разделяются нижним подчеркиванием. Пример:

`static final int MAX_WIDTH = 120;`

`static final String TABLE_NAME = "order";`

# **Желательно**:

10. Использовать существительное или словосочетание с существительным для имени класса или структуры. А для производного класса - сочетание с базовым классом (Button - PicturedButton)

11. Не использовать для коротких имён буквы, которые могут быть восприняты как цифры, и наоборот (bool b001 = (lo == l0) ? (I1 == 11) : (lOl != 101)).

Комментарии, документация

# **Обязательно**:

12. Используйте только // комментарии, но не /**/. Для быстрого комментирования-раскомментирования блоков кода пользуйтесь Edit/Comment(Uncomment) Selection

13. Пользуйтесь /// для создания шаблона XML документации для класса, члена данных и метода. Таблица всех тегов:

<table>
  <tr>
    <td>SECTION TAGS</td>
    <td>DESCRIPTION</td>
    <td>LOCATION</td>
  </tr>
  <tr>
    <td>summary</td>
    <td>Short description</td>
    <td>type or member</td>
  </tr>
  <tr>
    <td>remarks</td>
    <td>Describes preconditions and other additional information.</td>
    <td>type or member</td>
  </tr>
  <tr>
    <td>param</td>
    <td>Describes the parameters of a method</td>
    <td>method</td>
  </tr>
  <tr>
    <td>returns</td>
    <td>Describes the return value of a method</td>
    <td>method</td>
  </tr>
  <tr>
    <td>exception</td>
    <td>Lists the exceptions that a method or property can throw</td>
    <td>method, even or property</td>
  </tr>
  <tr>
    <td>value</td>
    <td>Describes the type of the data a property accepts and/or returns</td>
    <td>property</td>
  </tr>
  <tr>
    <td>example</td>
    <td>Contains examples (code or text) related to a member or a type</td>
    <td>type or member</td>
  </tr>
  <tr>
    <td>seealso</td>
    <td>Adds an entry to the See Also section</td>
    <td>type or member</td>
  </tr>
  <tr>
    <td>overloads</td>
    <td>Provides a summary for multiple overloads of a method</td>
    <td>first method in a overload list</td>
  </tr>
</table>


14. Объявляйте каждую переменную отдельной строкой и сразу инициализируйте.

15. Всегда объявляйте константные значения как const.

16. Все блоки, которые относятся к if, else, while, for, do, switch, foreach, должны быть заключены в {}, даже если там 0 или 1 операторов.

17. Switch обязательно должен иметь default, который обязан находиться последним в списке.

18. Если у вас присутствует else if, в конце обязательно должен быть else

19. Не модифицируйте объект в выражении больше одного раза (v[i] = ++i; i = ++i +1;)

# **Желательно**:

20. Иметь в методах только одну точку выхода (return). Иногда допускается предварительно проверить достаточность условий/параметров и выйти отдельным return, если метод не может выполняться дальше.

21. Не сравнивать логические значения, а уже использовать их (while(condition != false) vs while(condition)).

22. Оптимизировать код при инициализации: bool pos = (val > 0) вместо использования if/else.

**ООП**

23. Все члены-данные должны быть private.

24. Все варианты перегруженного метода должны использоваться для одной и той же цели и иметь сходное поведение.

25. Не должно быть никакой зависимости от порядка присвоения значений свойствам.

26. Не создавайте конструкторов, которые не до конца инициализируют экземпляр объекта.

27. Исключения должны выбрасываться только в действительно исключительных ситуациях, когда невозможно продолжить нормальную работу. Не бросайте исключений из деструкторов (финализаторов). Если метод бросает исключения, нужно описывать их в XML документации тег exception (кроме NET исключений). Если у программы существует какой-либо лог, всегда логируйте в него исключение перед выбросом. Выбрасывайте наиболее конкретное исключение. Ловите также конкретные виды исключений, а не в общем Exception или ApplicationException. Порождайте ваши исключения от ApplicationException. Не выбрасывайте исключений из конструктора исключения.

**Типы данных**

28. Не сравнивайте типы с плавающей запятой операторами == и !==

29. Для создания строк пользуйтесь String.Format или StringBuilder вместо конкатенации

30. Выполняйте преобразования из большего в меньший тип (long to int, например) только если вы абсолютно уверены, что часть значения не потеряется.

**Стиль кодирования**

31. Пишите унарные операторы слитно с операндом. Используйте скобки в выражениях. Отделяйте бинарные/тернарный операторы от операндов и скобок пробелами.

32. Всегда используйте пробелы вместо табуляций.

33. Не создавайте строки длиннее 100 символов.

34. Оформление кода, не указанное в данных стандартах, должно быть в едином стиле внутри одного проекта. Не допускается применение личных особенностей оформления кода в общем проекте.

