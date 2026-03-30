 Chat System (in C)

  💬 Overview

  A multi-threaded TCP chat application built in C that enables multiple clients
   to connect to a shared server and communicate in real time. The project
  showcases POSIX sockets, multithreading via pthreads, and mutex-based
  synchronization for safe concurrent operations.

  ✨ Features

  - Live message exchange across multiple connected clients
  - Supports up to 10 simultaneous users
  - Notifies all clients when someone joins or leaves
  - Thread-safe client management through mutex locks
  - Handles unexpected client disconnections gracefully

  🧰 Technologies Used

  - Language: C
  - Networking: POSIX Sockets
  - Concurrency: POSIX Threads (pthreads)
  - Compiler: GCC

  ⚙️ Installation & Usage

  1. 🖥️ Compile the Server

  gcc server.c -o server -pthread

  2. 💻 Compile the Client

  gcc client.c -o client -pthread

  3. 🚀 Run the Server

  ./server

  4. 🔌 Run Clients (in separate terminals)

  ./client

  ▎ 📝 Note: The server must be started before any clients attempt to connect.

  🧪 Testing

  - Launch the server, then open multiple client terminals.
  - Send a message from one client and confirm it appears on the others.
  - Terminate a client to verify disconnection handling works correctly.
  - Try sending blank messages or connecting more than 10 clients to test edge
  cases.

  📜 License
  
  This is an open-source project. 