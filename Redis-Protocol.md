Redis 프로토콜에 대해 정리한다.
Redis 서버로 Request 할 때는 다음과 같은 프로토콜을 사용한다.

* 데이터(예시) - 의미
* *3 - 뒤따라오는 명령어의 갯수
* $3 - 다음명령어길이값
* set - 명령어
* lee - 명령어

제일 처음에는 뒤에오는 토큰의 갯수(즉, 명령어의 갯수)를 *3 형태로 표현한다.
그다음에는 값의 길이를 $3 형태로 표현한다. 그다음에는 값을 입력한다.

HTTP 프로토콜처럼 단순한 텍스트 형태의 통신이며, 각 입력값들은 CR LF 로 구분되어야 한다.

Redis의 'set lee kim' 명령을 C++에서는 다음과 같이 표현할 수 있다.

```
char buffer[1024] = {0,};
strcpy(buffer, "*3\r\n$3\r\nset\r\n$3\r\nlee\r\n$3\r\nkim\r\n");
```

소켓을 열고 이 버퍼를 전송할 수 있다.

다음의 코드를 통해 Send에 필요한 프로토콜을 구성할 수 있다. 
인자로 명령어를 순서대로 넣어주면 되며 마지막에는 NULL을 입력해야한다. (ex : PrepareQuery("set", "key", "value", NULL)

```
bool cRedisDBConn::PrepareQuery(char* nCommand, ...)
{
	int index = 4;

	int command_count = 1;
	char* command_token = "";

	memset(m_send_buffer, 0, sizeof(m_send_buffer));

	va_list args;
	va_start(args, nCommand);

	memcpy(&m_send_buffer[index], "$", 1);
	index = index + 1;

	sprintf_s(&m_send_buffer[index], 2, "%d", strlen(nCommand));
	index = index + 1;

	memcpy(&m_send_buffer[index], "\r\n", 2);
	index = index + 2;

	memcpy(&m_send_buffer[index], nCommand, static_cast<int>(strlen(nCommand)));
	index = index + static_cast<int>(strlen(nCommand));

	memcpy(&m_send_buffer[index], "\r\n", 2);
	index = index + 2;

	while (command_token != NULL)
	{
		command_token = va_arg(args, char*);
		if (NULL == command_token)
			break;

		memcpy(&m_send_buffer[index], "$", 1);
		index = index + 1;

		sprintf_s(&m_send_buffer[index], 2, "%d", strlen(nCommand));
		index = index + 1;

		memcpy(&m_send_buffer[index], "\r\n", 2);
		index = index + 2;

		memcpy(&m_send_buffer[index], command_token, static_cast<int>(strlen(command_token)));
		index = index + static_cast<int>(strlen(command_token));

		memcpy(&m_send_buffer[index], "\r\n", 2);
		index = index + 2;

		++command_count;
	}

	va_end(args);

	index = 0;

	memcpy(&m_send_buffer[index], "*", 1);
	index = index + 1;

	sprintf_s(&m_send_buffer[index], 2, "%d", command_count);
	index = index + 1;

	memcpy(&m_send_buffer[index], "\r\n", 2);
	index = index + 2;

	return true;
}
```