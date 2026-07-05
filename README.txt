Para probarlo usar estos comandos:

bison -d -o parser.tab.cpp parser.y
flex  -o lex.yy.cpp scanner.l
g++ -std=c++11 parser.tab.cpp lex.yy.cpp -o compilador

o simplemente en el caso de tener los 5 archivos generados usar:
./compilador
