## 1. Haz que el servidor reciba señales

> En server.c
0. Incluye las librerias necesarias

``` c
#include <sys/types.h>
#include <signal.h>
```

1. Muestra el PID del proceso

``` c
ft_printf("PID: %i\n", getpid());
```

2. Recibe la señal y pasa el numero de esa señal a una funcion

``` c
void	ft_print_sig(int sig)
{
	ft_printf("signal %d recived\n", sig);
}

int	main(void)
{
	ft_printf("PID: %i\n", getpid());
	signal(SIGUSR1, ft_print_sig); //Funcion que recibe señales
	return (0);
}
```

3. Pon en pausa el server 
``` c
// server.c

#include <sys/types.h> 
#include <signal.h>
#include "./Libft/libft.h" //Mi libreria

void	ft_print_sig(int sig)
{
	ft_printf("signal %d recived\n", sig);
}

int	main(void)
{
	ft_printf("PID: %i\n", getpid()); //Recoge el PID y lo muestra
	signal(SIGUSR1, ft_print_sig); //Cuando se detecte una señal, llama a `ft_print_sig`
	while (1)
		pause(); //Suspende el server hasta que se detecte otra señal
	return (0);
}
```

4. Manda alguna señal desde `client.c`

Usa `kill` para mandar una señal al **PID** de `server.c` <br />
_`kill` retorna -1 si el PID es incorrecto_

``` c
// client.c

#include <sys/types.h> 
#include <signal.h>
#include "./Libft/libft.h" //Mi libreria

static int	ft_is_all_num(char *str)
{
	size_t	i;

	i = 0;
	while (str[i])
	{
		if (str[i] < '0' || str[i] > '9')
			return (0);
		i++;
	}
	return (1);
}

int	main(int argc, char **args)
{
	int	pid;

	if (argc != 3)
	{
		ft_printf("\033[1;31mWrong number of arguments!\n");
		ft_printf("\033[1;33mRun like these:\n%s <PID> <Message>\n", args[0]);
		exit(1);
	}
	if (!ft_is_all_num(args[1]))
	{
		ft_printf("\033[1;31mPID is invalid!\n");
		exit(1);
	}
	pid = ft_atoi(args[1]);
	if (kill(pid, SIGUSR1) == -1)
		ft_printf("\033[1;31mWrong PID\n");
	return (0);
}
```

***

## 2. Pasa el caracter ASCII a BINARIO
> Caracter 'a' <br />
> ASCII = 97 <br />
> a -> 97 -> 01100001 <br />

### Version sencilla
 -> Usar una funcion que lo convierta en binario
> Recoge el numero del caracter en ascii y luego lo paso a una string con el numero en base 2

``` c
// ft_itoa Modificado para convertir un numero a una base

size_t	ft_numlen(size_t n, int base)
{
	size_t		cnt;

	cnt = 0;
	while (n > 0)
	{
		cnt++;
		n /= base;
	}
	return (cnt);
}

char	*ft_itoa_unsig(size_t num, char *base) //Si pasas la base "01", pasara el num => str bin.
{
	char	*str;
	size_t	cnt;

	cnt = 0;
	if (num == 0)
		cnt++;
	cnt += ft_numlen(num, ft_strlen(base));
	str = ft_calloc(sizeof(char), cnt + 1);
	if (!str)
		return (0);
	while (cnt > 0)
	{
		str[--cnt] = base[num % ft_strlen(base)];
		num /= ft_strlen(base);
	}
	return (str);
}
```
Luego llamo a una funcion secundaria, que manda `SIGUSR1` o `SIGUSR2` dependiendo de si es `'0'` o `'1'`

``` c
static int	ft_send_bits(char *bin, int pid)
{
	size_t	i;

	i = 0;
	while (bin[i])
	{
		if (bin[i] == '0')
			if (kill(pid, SIGUSR1) == -1)
				return (0);
		if (bin[i] == '1')
			if (kill(pid, SIGUSR2) == -1)
				return (0);
		usleep(50);
		i++;
	}
	return (1);
}
```
> Llamo a ft_send_bits cuando ya tengo mi str con el codigo binario del caracter
> Hacerlo de esta forma, comporta que los caracteres `Unicode` no sean compatibles.

### Version con operadores de BITS
> Se pueden manejar bits con estos operadores: `&`, `|`, `^`, `~`, `<<` y `>>`

Para recoger un bit de un char, se usa:
``` c
(c >> bit) & 1 // bit es una variable que deberias inicializar como 8
```

Si lo que queremos es printear todos los bits, podemos incluirlo en un bucle:
``` c
#include <stdio.h>

int	main(void) 
{
	char	c;
	int		bit;

	c = 'a';
	bit = 8;
	while (bit--)
		printf("%d", (c >> bit) & 1);
	return 0;
}
```
***
