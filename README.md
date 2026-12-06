# GameStore.Frontend

A learning project built while following **Julio Casal**'s Blazor course on YouTube.

📺 Course video: [Blazor Full Course For Beginners — Julio Casal](https://www.youtube.com/watch?v=RBVIclt4sOo&list=PLeD0-5Hw0ZJ8U7NmCqObexO-mnuts2vi1&index=4)

## About

This repository contains the **frontend** of the GameStore app: a simple **Blazor** web application with **server-side rendering**, built step by step alongside the video.

It's the client for the **GameStore.Api** REST API, built in the [ASP.NET Core with .NET 8](https://www.youtube.com/watch?v=AhAxLiGC7Pc&list=PLeD0-5Hw0ZJ8U7NmCqObexO-mnuts2vi1) course, in its own repository: [GameStore](https://github.com/SamuelGaitkoski/GameStore).

## Connecting to the backend

The frontend talks to the API over HTTP. The URL of the backend is configured in `appsettings.json`, so the frontend knows where to send its requests. When running locally, the API listens on:

```
http://localhost:5277
```

## Tech stack

- .NET 8
- Blazor (server-side rendering)
