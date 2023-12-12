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
> <br />
> | ---------------------------- | <br />
> | 256 | 32 | 16 | 8 | 6 | 4 | 2 | 1 | <br />
> |-----|----|---|--|--|--|--|--| <br />
> |  0  |  1 |  0 | 0 | 0 | 0 | 0 | 1 | <br />
> |-----------------------------| <br />




***
