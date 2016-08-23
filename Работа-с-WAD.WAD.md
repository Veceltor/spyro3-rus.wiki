[WAD_Unpacker](http://www.spyro-realms.com/go?https://raw.githubusercontent.com/Veceltor/spyro3-rus/master/scripts/WAD_Unpacker.py) - распаковывает субфайлы в папку /sf.
[WAD_Repacker](http://www.spyro-realms.com/go?https://raw.githubusercontent.com/Veceltor/spyro3-rus/master/scripts/WAD_Repacker.py) - запаковывает субфайлы обратно в WAD.WAD.

Формат:
В начале WAD.WAD расположена таблица файлов размером 2048 байт.
Запись для одного файла занимает 8 байт.
4 байта unsigned int - смещение суб-файла от начала;
4 байта unsigned int - размер файла в байтах. 