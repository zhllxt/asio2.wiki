```c++
测试rpc的远程函数为:std::string echo(std::string a)

参数std::string为128长度的字符:std::string str(128, 'A');

rpc测试的硬件参数:内存8G,cpu(i5 4590)4核3.30GHZ.

rest_rpc和asio2测试所用的asio均为1.12.2版本.

为什么不用别的rpc库测试?因为其它库的测试代码不会写,rest_rpc简单好写.
rest_rpc在这里:https://github.com/qicosmos/rest_rpc

测试的时间为2020-01-18直接下载的rest_rpc的master版本,
rest_rpc的版本为:https://github.com/qicosmos/rest_rpc/tree/e91d5f783888b148d58afd6eb45722507f95b803
asio2的版本为:https://github.com/zhllxt/asio2/tree/9f10555cfdd58026614907e5737f70a6608aa34c
因为asio2的这个版本改进了tcp::dgram的性能,这个版本之前的版本是不行的,之前版本由于tcp::dgram存在问题,导致rpc性能比rest_rpc要低.

我也在本机简单做过和最基本的asio性能测试的比较([asio自带性能测试在这里]
(https://github.com/chriskohlhoff/asio/tree/master/asio/src/tests/performance)),
效率几乎没有差别,所以经过封装后的asio2效率也基本没有下降.

也对asio2的udp做了一个简单的qps测试,数据大小64字节,测试结果比asio自带的udp示例的qps低了约1%到2%之间.

由于rpc是依赖在tcp的基础上实现的,所以其它的性能测试我也懒得做了.
包括这里也只做了单连接的本地测试,其它的测试也不想做了,只要经过封装后
的asio2性能没有发现下降很厉害就行了.
```

## asio2的测试代码:
##### server:
```c++
#include <asio2/asio2.hpp>

decltype(std::chrono::steady_clock::now()) t1 = std::chrono::steady_clock::now();
decltype(std::chrono::steady_clock::now()) t2 = std::chrono::steady_clock::now();
std::size_t qps = 0;
bool first = true;
std::string echo(std::string a)
{
	if (first)
	{
		first = false;
		t1 = std::chrono::steady_clock::now();
		t2 = std::chrono::steady_clock::now();
	}

	qps++;
	decltype(std::chrono::steady_clock::now()) t3 = std::chrono::steady_clock::now();
	auto ms = std::chrono::duration_cast<std::chrono::seconds>(t3 - t2).count();
	if (ms > 1)
	{
		t2 = t3;
		ms = std::chrono::duration_cast<std::chrono::seconds>(t3 - t1).count();
		double speed = (double)qps / (double)ms;
		printf("%.1lf\n", speed);
	}
	return a;
}

int main(int argc, char *argv[])
{
	asio2::rpc_server server;

	server.bind("echo", echo);
	server.start("0.0.0.0", "8080", asio2::use_dgram);

	while (std::getchar() != '\n');

	return 0;
};
```

##### client:
```c++
#include <asio2/asio2.hpp>

std::string str(128, 'A');

std::function<void()> sender;

int main(int argc, char *argv[])
{
	asio2::rpc_client client;

	sender = [&]()
	{
		client.async_call([](asio::error_code ec, std::string v)
		{
			if (!ec)
				sender();
		}, "echo", str);
	};

	client.bind_connect([&](asio::error_code ec)
	{
		sender();
	});

	client.start("127.0.0.1", "8080", asio2::use_dgram);

	while (std::getchar() != '\n');

	return 0;
};
```

## rest_rpc的测试代码:
##### server:
```c++
#include <rpc_server.h>
using namespace rest_rpc;
using namespace rpc_service;
#include <fstream>

decltype(std::chrono::steady_clock::now()) t1 = std::chrono::steady_clock::now();
decltype(std::chrono::steady_clock::now()) t2 = std::chrono::steady_clock::now();
std::size_t qps = 0;
bool first = true;

std::string echo(rpc_conn conn, std::string a) {

	if (first)
	{
		first = false;
		t1 = std::chrono::steady_clock::now();
		t2 = std::chrono::steady_clock::now();
	}

	qps++;
	decltype(std::chrono::steady_clock::now()) t3 = std::chrono::steady_clock::now();
	auto ms = std::chrono::duration_cast<std::chrono::seconds>(t3 - t2).count();
	if (ms > 1)
	{
		t2 = t3;
		ms = std::chrono::duration_cast<std::chrono::seconds>(t3 - t1).count();
		double speed = (double)qps / (double)ms;
		printf("%.1lf\n", speed);
	}

	return a;
}


int main() {
	rpc_server server(8080, std::thread::hardware_concurrency());

	server.register_handler("echo", echo);

	server.run();

	return 0;
}
```

##### client:
```c++
#include <iostream>
#include <rpc_client.hpp>
#include <chrono>
#include <fstream>
#include "codec.h"
#include <string>
using namespace rest_rpc;
using namespace rest_rpc::rpc_service;

std::string str(128, 'A');

void test_performance1() {
	rpc_client client("127.0.0.1", 8080);
	bool r = client.connect();
	if (!r) {
		std::cout << "connect timeout" << std::endl;
		return;
	}

	for (;;) {
		auto future = client.async_call<FUTURE>("echo", str);
		auto status = future.wait_for(std::chrono::seconds(2));
		if (status == std::future_status::deferred) {
			std::cout << "deferred\n";
		}
		else if (status == std::future_status::timeout) {
			std::cout << "timeout\n";
		}
		else if (status == std::future_status::ready) {
		}
	}
}

int main() {
	test_performance1();
	return 0;
}
```