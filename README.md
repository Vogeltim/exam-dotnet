# Windows .NET: Exam identity check

Verifies the test taker when the exam starts. This is the Windows .NET version, written in C#.

Single capture at login, with a second check if the proctor flags the session.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Quick start

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

Keep the engine files next to the built executable, or the service can't find them.

I tested this on a couple of devices only. Your results may differ.
