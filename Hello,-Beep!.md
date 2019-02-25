Welcome to the Beep tutorial! In this part, we'll learn how to load a song, initialize the speaker, and wake up your neighbors.

The first thing we obviously need is the [Beep library](https://github.com/faiface/beep/) (I expect you have the Go programming language installed), which you can install with this command:

```
$ go get -u github.com/faiface/beep
```

We'll start with a plain main function and we'll import the Beep package:

```go
package main

import "github.com/faiface/beep"

func main() {
	// here we go!
}
```

Put some MP3/WAV/OGG/FLAC song in the directory of your program. I put `Rockafeller Skank.mp3` by the awesome [Fatboy Slim](https://en.wikipedia.org/wiki/Fatboy_Slim). You can put any song you like.

Now, we need to open the file, so that we can decode and play it. We do this simply with the standard `os.Open`:

```go
package main

import (
	"log"
	"os"

	"github.com/faiface/beep"
)

func main() {
	f, err := os.Open("Crescendolls.mp3")
	if err != nil {
		log.Fatal(err)
	}
}

```