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
> `kill` retorna -1 si el PID es incorrecto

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

## 2. Caracter => BITS

Solo se pueden usar las señales `SIGUSR1` y `SIGUSR2`. <br />
El cliente convertira un caracter a binario, para luego mandar `'0'` con una señal y/o `'1'` con la otra.

> ** Despues, el server se encargara de recomponer los bits en el caracter.

> Caracter 'a' <br />
> ASCII = 97 <br />
> a -> 97 -> 01100001 <br />

### Version ITOA_BASE 
> Usar una funcion que pase un `char` a una `string` con su codigo binario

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

``` c
static int	ft_send_str(char *mess, int pid)
{
	size_t	i;
	char	*bin;

	i = 0;
	while (mess[i])
	{
		bin = ft_unsig_tobase(mess[i], 'b'); //Llama a Itoa con base "01"
		if (!bin)
			return (0);
		while (ft_strlen(bin) < 8)
			bin = ft_strjoin_free_snd("0", bin); //Si la longitud no es 8, le añade '0' delante
		if (!ft_send_bits(bin, pid)) //Envia la string con el codigo binario para que envie caracter por caracter
		{
			free(bin);
			return (0);
		}
		free(bin);
		usleep(50);
		i++;
	}
	return (1);
}
```
> Hacerlo de esta forma, comporta que los caracteres `Unicode` no sean compatibles.

### Version con operadores de BITS
> Se pueden manejar bits con estos operadores: `&`, `|`, `^`, `~`, `<<` y `>>`

Para recoger un `bit` de `X pos` de un `caracter`, se usa:
``` c
(c >> bit) & 1 // `bit` es una variable que deberias inicializar como 8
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
Solo queda mandar los bits:

``` c
static int	ft_send_bits(char ch, int pid)
{
	size_t	i;
	size_t	bit;

	i = 8;
	while (i--)
	{
		bit = (c >> i) & 1;
		if (!bit)
			if (kill(pid, SIGUSR1) == -1) //Si es '0' manda SIGUSR1
				return (0);
		if (bit)
			if (kill(pid, SIGUSR2) == -1) //Si es '1' manda SIGUSR2
				return (0);
		usleep(50);
	}
	return (1);
}

static int	ft_send_str(char *mess, int pid)
{
	size_t	i;

	i = 0;
	while (mess[i])
	{
		if (!ft_send_bits(mess[i], pid)) //Mando un char a la funcion `ft_send_bits` y se encargara de mandar cada bit
			return (0);
		usleep(50);
		i++;
	}
	return (1);
}
```
***

## 3. BITS => Caracter

Desde `client` hemos mandado `SIGUSR1` y `SIGUSR2` como `'0'` y/o `'1'` para cada bit. <br />
Ahora desde server tenemos que recomponer esos bits y transformarlos en un caracter

> BITS = 01100001 <br />
> Num = 97 <br />
> 01100001 -> 97 -> a <br />

### Version ATOI_BASE
> Recogera todos los bits en una cadena de ocho chars y luego lo pasara a base decimal.

1. Recoger BITS
``` c
void	ft_print_sig(int sig)
{
	static char	bin[8];
	static int	bit = 0;

	if (bit == 0)
		ft_bzero(bin, 8);
	if (sig == SIGUSR1)
		bin[bit] = '0';
	else if (sig == SIGUSR2)
		bin[bit] = '1';
	bit++;
	if (bit == 8)
	{
		ft_printf("%c", ft_atoi_base(bin, 2)); //Cuando tengamos la cadena entera, usa la base 2 para convertirlo de nuevo en num
		bit = 0;
	}
}
```
2. ATOI_BASE
``` c
static int	ft_accepted(char c, int base)
{
	char	*str;
	int		i;

	i = 0;
	str = "0123456789ABCDEF";
	if (c >= 'a' && c <= 'f')
		c -= 32;
	while (i < base)
	{
		if (c == str[i])
			return (str[i] - '0');
		i++;
	}
	return (-1);
}

int	ft_atoi_base(const char *str, int base)
{
	int		cnt;
	int		sign;
	int		find;

	cnt = -1;
	find = 0;
	sign = 1;
	while (str[++cnt] < 33)
		if ((str[cnt] < 9 || str[cnt] > 13) && str[cnt] != ' ')
			return ('\0');
	if (str[cnt] == '-' || str[cnt] == '+')
	{
		if (str[cnt] == '-')
			sign *= -1;
		cnt++;
	}
	while (str[cnt] && (ft_accepted(str[cnt], base) != -1))
	{
		find *= base;
		find += ft_accepted(str[cnt], base);
		cnt++;
	}
	return (find * sign);
}
```
> Si en `client` se ha mandado con [Operadores de BITS](https://github.com/Sulig/Minitalk/wiki/Proyecto#version-con-operadores-de-bits)
> <br /> Puede soportar los `Unicode`

### Version con operadores de BITS
> Se pueden manejar bits con estos operadores: `&`, `|`, `^`, `~`, `<<` y `>>`

Para cambiar un `bit` de `X pos` en un `caracter`, se usa:
``` c
ch |= (1 << bit); // `bit` es una variable que deberias inicializar como 7
```
> _**Por que inicializar a 7?**_ <br />
> Porque un `char` no deja de ser un `array de bits`, **la primera posicion siempre es `0`**. <br />
> Por lo tanto, **la ultima posicion es:** `longitud - 1` => `7`

``` c
void	ft_print_sig(int sig)
{
	static char	ch;
	static int	bit = 7;

	if (bit == 7)
		ch = 0;
	if (sig == SIGUSR2) //Cuando recibe SIGUSR2, quiero que modifique el bit a 1
		ch |= (1 << bit);
	bit--;
	if (bit == -1)
	{
		ft_printf("%c", ch);
		bit = 7;
	}
}
```

