# Сборка дочерних проектов.
SConscript([
	'Lib/GEng/SConscript',
])

Import('envGEng', 'dirsIncLibGEng', 'dirsLibGEng', 'libsGEng')

# Пути поиска исполняемых библиотек.
dirsLibProj = [
	'Lib/GEng',
]

# Исполняемые библиотеки.
libsProj = [
    'GEng',
]

# Пути поиска заголовочных файлов.
dirsIncProj = [
	'Lib',
	'Lib/GEng',
	'Lib/GEng/Lib',
]

# Файлы кода.
filesSrcProj = Split("""
    Main.cpp
""")

# Среда приложений (общие параметры сборки).
envApp = envGEng.Clone(
	# Папки поиска заголовочных файлов. Например #include "glm/glm.hpp" найдет в "Lib/glm/glm.hpp".
	# Также нужно для отслеживания изменений в .h файлах (неявные зависимости).
	CPPPATH = dirsIncLibGEng + dirsIncProj,

	# Пути поиска исполняемых библиотек.
	LIBPATH = dirsLibGEng + dirsLibProj,

	# Исполняемые библиотеки.
	LIBS = libsProj + libsGEng,
)

# Приложение.
envApp.Program('RpPlan', filesSrcProj)

# Генератор деревьев.
envAppTreeGen = envApp.Clone()
envAppTreeGen.Append(CPPDEFINES = ['M_TreeGen'])
# Отдельный префикс объектных файлов (сборка из того же Main.cpp).
envAppTreeGen.Append(OBJPREFIX = 'TreeGen_')
envAppTreeGen.Program('TreeGen', filesSrcProj)
