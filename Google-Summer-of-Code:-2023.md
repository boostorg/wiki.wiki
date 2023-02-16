For a general overview of Google Summer of Code (GSoC) and Boost's related activities, please read [GSoC Overview](./Google-Summer-of-Code%3A-Overview)

# Suggested GSoC project proposals

## [Boost.Asio](https://github.com/chriskohlhoff/asio): [random_access_file](https://www.boost.org/doc/libs/1_81_0/doc/html/boost_asio/reference/random_access_file.html) support in FreeBSD/kqueue
Potential mentor: Vinícius Oliveira

### Requirements
- Solid knowledge on basic C++
- Experience with some event-oriented IO framework (e.g. epoll(), kqueue, IOCP)
- Basic experience with C++ templates
- It isn't afraid to spend a whole day reading manpages

### Background

Boost.Asio is a proactor framework for networking programming that abstracts the differences among the different operating systems. Boost.Asio 1.78 added support for file operations through completion ports on Windows, and io_uring on Linux. Platforms that make use of the kqueue backend (e.g. FreeBSD) currently lack support for file IO.

Kqueue can be configured to receive IO completion events for operations initiated by POSIX AIO (`aio_read()` + `SIGEV_KEVENT`). Boost.Asio kqueue backend (`<asio/detail/impl/kqueue_reactor.ipp>`) must be modified to make use of this support. `asio::stream_file` need **NOT** to be supported as POSIX AIO requests always expect an offset.

### Competency test

1. Write a C program that copies the contents of a source file to a destination file. The program must use a buffer of just 1024 bytes. Input files may be larger than 1024 bytes. POSIX AIO must be used to perform read and write operations. Kqueue must be used to consume notification of IO completion events.
2. Implement [a Boost.Asio service](https://www.boost.org/doc/libs/1_81_0/doc/html/boost_asio/examples/cpp03_examples.html#boost_asio.examples.cpp03_examples.services) that uses kqueue in a separate thread to handle UNIX signals and post the results to the main `asio::io_context` thread.
