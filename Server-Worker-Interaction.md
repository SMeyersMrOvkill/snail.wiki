
![snail1](https://github.com/SMeyersMrOvkill/snail/assets/67448564/339d191b-bb54-4ac0-8fc7-bf49562da520)

# Server-Worker Interaction

## Authors

Human Operator: Samuel L Meyers

Primary AI: Cerebrum 8x7b

## Notes

The worker is designed to ( for most requests ) generate an index.md, which is rendered as the only content if present.

If not present, the files are viewed as a 1-deep directory of files. No subdirectories.

## Purpose

The server-worker interaction is responsible for handling requests from individual users and generating a series of files as base64 strings. The generated files are then stored on the server for later retrieval.

## Roles

- Server: The server acts as an authoritative transfer agent, receiving requests from individual users and forwarding them to the worker. The server also stores the generated files for later retrieval.
- Worker: The worker is a Python script that generates a series of files as base64 strings based on the received requests. The files are generated using a combination of Python's built-in modules and third-party libraries. The files are then sent back to the server as a single base64 string.

## Steps

1. A user sends a request to the server.
2. The server receives the request and forwards it to the worker.
3. The worker generates a series of files as base64 strings based on the received request. The files are generated using a combination of Python's built-in modules and third-party libraries.
4. The worker sends the generated files back to the server as a single base64 string.
5. The server splits the base64 string into individual files and stores them for later retrieval.

## Technical Details

- The server and worker communicate using a specific protocol, such as HTTP or a custom protocol.
- The generated files are stored on the server using a file storage system, such as a database or a file system.
- The generated files are encoded as base64 strings to ensure that they can be safely transmitted over the network.
- The worker generates the files using a combination of Python's built-in modules and third-party libraries.
- The server splits the base64 string into individual files and stores them for later retrieval.