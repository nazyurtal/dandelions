# Dandelions

A two-player strategy game where one player plants dandelions and the other spreads their seeds.

[Play on one device](https://nazyurtal.github.io/dandelions/)

## How to play

1. Choose a 4×4, 5×5 or 6×6 board.
2. The **Dandelions** player plants a flower on an empty square. Each row can hold only one flower. **Wind** chooses a direction to spread seeds.
3. Take turns. Each of the eight wind directions can be used only once.

Wind wins by covering the board. The Dandelions player wins if the board still has gaps when all eight directions are used or no legal planting move remains.

## Play online

The browser demo supports shared-device play. For separate devices, run the server with Node.js 22 from the project folder.

```sh
node server.js
```

Open [localhost:8080](http://localhost:8080) on the host computer and create a room. The second player opens the same server using its network address and enters the room code.

Rooms are stored in memory and disappear when the server restarts. See [deployment](DEPLOY.md) and [security](SECURITY.md) before hosting publicly.

## Support

For questions or bug reports, [open an issue](https://github.com/nazyurtal/dandelions/issues). Include your browser and steps to reproduce the problem.

Maintained by [Naz Yurtal](https://github.com/nazyurtal).
