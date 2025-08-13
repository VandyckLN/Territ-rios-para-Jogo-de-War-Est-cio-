# Makefile para o projeto de Territórios para Jogo de War

# Compilador
CC = gcc

# Flags de compilação
CFLAGS = -Wall -Wextra

# Arquivos fonte
SRC1 = war_game.c
SRC2 = war_game_aprimorado.c

# Executáveis
EXEC1 = war_game
EXEC2 = war_game_aprimorado

# Regra padrão
all: $(EXEC1) $(EXEC2)

# Compilação da versão básica
$(EXEC1): $(SRC1)
	$(CC) $(CFLAGS) -o $(EXEC1) $(SRC1)

# Compilação da versão aprimorada
$(EXEC2): $(SRC2)
	$(CC) $(CFLAGS) -o $(EXEC2) $(SRC2)

# Limpar arquivos compilados
clean:
	rm -f $(EXEC1) $(EXEC2)

# Executar a versão básica
run:
	./$(EXEC1)

# Executar a versão aprimorada
run_aprimorado:
	./$(EXEC2)
