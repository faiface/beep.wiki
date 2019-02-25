In this part, we'll learn how to compose new, more complex streamers out of simpler ones and how to control their playback.

We'll start roughly where we left off in the previous part (exluding the resampling). If you don't have the code, here it is:

```go
package main

import (
	"log"
	"os"
	"time"

	"github.com/faiface/beep"
	"github.com/faiface/beep/mp3"
	"github.com/faiface/beep/speaker"
)

func main() {
	f, err := os.Open("Rockafeller Skank.mp3")
	if err != nil {
		log.Fatal(err)
	}

	streamer, format, err := mp3.Decode(f)
	if err != nil {
		log.Fatal(err)
	}
	defer streamer.Close()

	speaker.Init(format.SampleRate, format.SampleRate.N(time.Second/10))

	done := make(chan bool)
	speaker.Play(beep.Seq(streamer, beep.Callback(func() {
		done <- true
	})))

	<-done
}
```

Before we get into the hard-core composing and controlling, I'll teach you how you can observe a streamer, if it is a [`StreamSeeker`](https://godoc.org/github.com/faiface/beep#StreamSeeker). Namely, how you can check it's current playing position.

A `StreamSeeker` (which our `streamer` is) has three interesting methods: `Len() int`, `Position() int`, and `Seek(p int) error`. Note that all of the methods accept and return `int`s, not `time.Duration`. That's because a streamer itself doesn't know its sample rate, so all it can do is work with positions in the number of samples. We know the sample rate, though. We can use the `format.SampleRate.D` method to convert those `int`s to `time.Duration`. With this knowledge, we can easily track the current position of our streamer:

```go
	done := make(chan bool)
	speaker.Play(beep.Seq(streamer, beep.Callback(func() {
		done <- true
	})))

	for {
		select {
		case <-done:
			return
		case <-time.After(time.Second):
			speaker.Lock()
			fmt.Println(format.SampleRate.D(streamer.Position()).Round(time.Second))
			speaker.Unlock()
		}
	}
```

We've replaced the simple `<-done` line with a more complex loop. It finishes when the playback finishes, but other than that, it prints the current streamer position every second.

Let's analyze how we do that. First, we lock the speaker with `speaker.Lock()`. Why is that? The speaker is pulling data from the `streamer` in the background, concurrently with the rest of the program. Locking the speaker temporarily prevents it from accessing all streamers. That way, we can safely access active streamers without running into race conditions.

After locking the speaker, we simply convert the `speaker.Position()` to a `time.Duration`, round it to seconds and print it out. Then we unlock the speaker so that the playback can continue.

Let's run it!

```
$ go run tracking.go
1s
2s
3s
4s
5s
6s
...
```

Works perfectly!

Now onto some composing and controlling!

## Loop

