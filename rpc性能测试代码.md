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

void run_rpc_server(std::string_view host, std::string_view port)
{
	asio2::rpc_server server;

	server.bind("echo", echo);
	server.start(host, port, asio2::use_dgram);

	while (std::getchar() != '\n');
}

int main(int argc, char *argv[])
{
	run_rpc_server("0.0.0.0", "8080");
	return 0;
};
```

##### client:
```c++
#include <asio2/asio2.hpp>

std::string str(128, 'A');

std::function<void()> sender;

void run_rpc_client(std::string_view host, std::string_view port)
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

	client.start(host, port, asio2::use_dgram);

	while (std::getchar() != '\n');
}


int main(int argc, char *argv[])
{
	run_rpc_client("127.0.0.1", "8080");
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