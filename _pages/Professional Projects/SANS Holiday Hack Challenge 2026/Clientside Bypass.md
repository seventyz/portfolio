---
title: "Client-Side Validation Bypass | Holiday Hack Hero"
date: "2026-12-11"
tags:
    - javascript
thumbnail: "/assets/img/thumbnail/holidayhackhero.png"
---
# Introduction
***
**Challenge: A browser rhythm game whose hardest song is too fast to play by hand. Clear it and land on the leaderboard.**

![title](/assets/img/thumbnail/holidayhackhero.png "menu holiday hack hero")

Important hints provided:
- When a job is too fast for human hands, ask what else in your browser can press buttons. The page is more than what's drawn on screen.
- Your browser's developer tools show what the game keeps in memory and what it reports when a song ends. Anything the game can do, you can do too.
- The game may care when each note arrives, not just whether it does. A performance that's impossibly perfect can look just as wrong as a sloppy one.

# Reconnaissance
***
To begin, I started by interacting with the game as a regular user and played the easy level (which I quickly learned really wasn't that easy!)

Using Firefox DevTools, we are able to map the client-side scripts, requests, and assets loaded by the application to trace how the game runs and communicates with the backend. During my first attempt, I noticed that the client frequently sends an HTTP POST request to an endpoint called submit-score.

![submitscore](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/apisubmitscore.png "POST Requests with failed score")
(Ignore my score here, as the screenshot was taken after completing the challenge. I love rhythm games.)

Upon further investigation, we are able to see two JavaScript files, game-common.js and game.js. Both contain functions that reference the API endpoint submit-score. However, the one that creates the POST requests during the runtime of the game is within the game.js script:

![gamejsfunction](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/gamejsanticheat.png "game.js function")

At this point, I turned to Gemini to help generate ideas for how I could edit this POST request in order to bypass the anti-cheat system.

# Testing & Solutions
***

The only tool I've had experience with that interacts with APIs was Bruno, but Gemini suggested that I use the DevTools console to either call API.complete to replace the values before they were sent to the backend or send a raw POST to /api/session/complete-challenge. I tried the latter first.

First, we had to account for the anti-cheat validation by sending a POST request every 5 seconds. Then, after using a prototype script, it was revealed that the backend also validates the incremental increase of the game score over each POST request. So the two goals are to send a POST request every 5 seconds and to increase the game score over each response at a natural rate.

Looking at the POST request generated while playing the game, we are able to find that the approximate time it takes to finish the hard song is around 75000 ms, and using the leaderboard we can see that the max score possible is 100,500. We are also able to gather that the max notes possible is 402 after viewing a failure screen.

Also, as mentioned earlier, there is an API endpoint called complete-challenge. After testing, this seems to be the POST request the game submits after the song completes to validate whether the challenge was completed correctly. So, this is imitated in the script as well.

Using this information, this was the final script I landed on for my original attempt after some rehashing with Gemini:

```
(() => {
  const targetSessionId = "<YOUR_SESSION_ID>";
  const songKey = "winter_oveland_hard";
  const intervalMs = 5000;
  const maxElapsedMs = 75000;
  const targetScore = 100500;
  const totalTicks = Math.floor(maxElapsedMs / intervalMs);
  const scoreStep = Math.ceil(targetScore / totalTicks);
  const maxNotes = 402;
  const pointsPerPerfect = (typeof gameConfig !== "undefined" && gameConfig.perfectScore) || 100;

  // Keep global SESSION_ID aligned if the app reads it
  if (typeof SESSION_ID !== "undefined") {
    SESSION_ID = targetSessionId;
  }

  let timer = null;

  (async () => {
    const startWallTime = performance.now();
    let simTime = 0;
    let score = 0;
    let tickCount = 0;

    async function finishChallenge() {
      const finalPerfects = Math.min(maxNotes, Math.max(1, Math.round(score / pointsPerPerfect)));
      const resourceId = (typeof RESOURCE_ID !== "undefined" && RESOURCE_ID) || "<YOUR_RESOURCE_ID>";

      try {
        const resp = await fetch("/api/session/complete-challenge", {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            session_id: targetSessionId,
            song: songKey,
            accuracy: 100,
            total_notes: maxNotes,
            hits: { perfect: finalPerfects, great: 0, good: 0, miss: 0 },
            score,
            resource_id: resourceId
          })
        });
        const data = await resp.json();
        console.log("complete-challenge response:", data);
      } catch (err) {
        console.error("complete-challenge error:", err);
      }
    }

    async function sendHeartbeat() {
      const elapsed = performance.now() - startWallTime;
      if (elapsed > maxElapsedMs) {
        clearInterval(timer);
        console.log(`Stopped submit-score loop at score=${score}; completing challenge...`);
        await finishChallenge();
        return;
      }

      tickCount += 1;
      score = Math.max(score, Math.min(targetScore, tickCount * scoreStep));
      const perfectHits = Math.min(maxNotes, Math.max(1, Math.round(score / pointsPerPerfect)));

      const payload = {
        session_id: targetSessionId,
        song: songKey,
        accuracy: 100,
        score,
        hits: { perfect: perfectHits, great: 0, good: 0, miss: 0 },
        max_combo: perfectHits,
        current_time: simTime,
        is_passing: true
      };

      try {
        const resp = await fetch("/api/session/submit-score", {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(payload)
        });
        const data = await resp.json();
        console.log(
          `[${Math.round(elapsed)}ms] tick=${tickCount} score=${score} time=${simTime}`,
          data
        );
      } catch (err) {
        console.error("submit-score error:", err);
      }

      simTime += intervalMs;
    }

    sendHeartbeat();
    timer = setInterval(sendHeartbeat, intervalMs);
  })();
})();
```



A lesson I have learned while writing this is to *always record during the process* instead of afterwards. Upon trying to replicate the original results, I received the **Challenge Completed** message, when originally I had been given feedback that my timing between POST requests was wrong, which led me to also attempt the original suggestion by Gemini.

Using the same assumptions from the other script and a lot of help from Gemini, I was able to create a script that intercepts any submit-score outbound API call and alters the variables as the game is running to appear as though I am playing perfectly:

```
(() => {
  const targetSessionId = "<YOUR_SESSION_ID>";
  const songKey =
    (typeof gameState !== "undefined" && gameState.currentSong) ||
    "winter_oveland_hard";
  const intervalMs = 150;
  const notesPerTick = 1;
  const maxNotes = 402;
  const targetScore = 100500;
  const pointsPerNote = targetScore / maxNotes; // 250 per note -> 100,500
  let completed = false;
  let wasPlaying = false;

  if (typeof SESSION_ID !== "undefined") {
    SESSION_ID = targetSessionId;
  }
  if (typeof gameState !== "undefined") {
    if (gameState.hits) {
      gameState.hits.great = 0;
      gameState.hits.good = 0;
      gameState.hits.miss = 0;
    }
    if ("isPassing" in gameState) gameState.isPassing = true;
  }

  function normalizeSessionBody(url, rawBody) {
    if (!rawBody || typeof rawBody !== "string") return rawBody;
    try {
      const parsed = JSON.parse(rawBody);
      if (parsed && typeof parsed === "object") {
        parsed.session_id = targetSessionId;
        if (parsed.hits && typeof parsed.hits === "object") {
          parsed.hits.great = 0;
          parsed.hits.good = 0;
          parsed.hits.miss = 0;
        }
        if ("accuracy" in parsed) parsed.accuracy = 100;
        if ("total_notes" in parsed) parsed.total_notes = maxNotes;
        if (url.includes("/api/session/submit-score") || "is_passing" in parsed) {
          parsed.is_passing = true;
        }
        return JSON.stringify(parsed);
      }
    } catch (_) {
      // Pass non-JSON bodies through unchanged
    }
    return rawBody;
  }

  if (typeof API !== "undefined" && typeof API.call === "function" && !API.__session040bHooked) {
    const origCall = API.call.bind(API);
    API.call = async function (endpoint, data = {}) {
      if (data && typeof data === "object") {
        data.session_id = targetSessionId;
        if (data.hits && typeof data.hits === "object") {
          data.hits.great = 0;
          data.hits.good = 0;
          data.hits.miss = 0;
        }
        if ("accuracy" in data) data.accuracy = 100;
        if ("total_notes" in data) data.total_notes = maxNotes;
        if (endpoint === "/api/session/submit-score" || "is_passing" in data) {
          data.is_passing = true;
        }
      }
      return origCall(endpoint, data);
    };
    API.__session040bHooked = true;
  }

  if (!window.__session040bFetchHooked) {
    const origFetch = window.fetch.bind(window);
    window.fetch = async function (input, init = {}) {
      const url = typeof input === "string" ? input : (input && input.url) || "";
      if (url.includes("/api/session/") && init && typeof init.body === "string") {
        init = { ...init, body: normalizeSessionBody(url, init.body) };
      }
      return origFetch(input, init);
    };
    window.__session040bFetchHooked = true;
  }

  async function completeChallenge(reason) {
    if (completed) return;
    completed = true;
    clearInterval(timer);

    if (typeof gameState !== "undefined") {
      gameState.hits = { perfect: maxNotes, great: 0, good: 0, miss: 0 };
      gameState.maxCombo = Math.max(gameState.maxCombo || 0, maxNotes);
      gameState.score = Math.max(gameState.score || 0, targetScore);
    }

    const activeSong =
      (typeof gameState !== "undefined" && gameState.currentSong) || songKey;
    const resourceId =
      (typeof RESOURCE_ID !== "undefined" && RESOURCE_ID) ||
      "<YOUR_RESOURCE_ID>";

    const payload = {
      session_id: targetSessionId,
      song: activeSong,
      accuracy: 100,
      total_notes: maxNotes,
      hits: { perfect: maxNotes, great: 0, good: 0, miss: 0 },
      score: targetScore,
      resource_id: resourceId
    };

    console.log(`Sending /api/session/complete-challenge (${reason}):`, payload);

    try {
      const resp = await fetch("/api/session/complete-challenge", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(payload)
      });
      const text = await resp.text();
      let parsed;
      try {
        parsed = JSON.parse(text);
      } catch (_) {
        parsed = text;
      }
      console.log(`complete-challenge HTTP ${resp.status}:`, parsed);
    } catch (err) {
      console.error("complete-challenge fetch error:", err);
    }
  }

  const timer = setInterval(async () => {
    if (completed || typeof gameState === "undefined") return;

    const isPlaying = Boolean(gameState.isPlaying);
    if (isPlaying) {
      wasPlaying = true;
    }

    if (wasPlaying && !isPlaying) {
      await completeChallenge("song ended");
      return;
    }

    if (!isPlaying) return;

    if (gameState.hits) {
      gameState.hits.great = 0;
      gameState.hits.good = 0;
      gameState.hits.miss = 0;
    }

    const currentTotal =
      (gameState.hits?.perfect || 0) +
      (gameState.hits?.great || 0) +
      (gameState.hits?.good || 0) +
      (gameState.hits?.miss || 0);

    if (currentTotal >= maxNotes) {
      await completeChallenge("reached 402 notes");
      return;
    }

    const add = Math.min(notesPerTick, maxNotes - currentTotal);
    gameState.hits.perfect = (gameState.hits.perfect || 0) + add;
    gameState.combo = (gameState.combo || 0) + add;
    gameState.maxCombo = Math.max(gameState.maxCombo || 0, gameState.combo);
    gameState.score = Math.min(
      targetScore,
      Math.max(gameState.score || 0, (gameState.score || 0) + add * pointsPerNote)
    );
  }, intervalMs);

  console.log("Armed for session 040b1a7f-65c3-48a4-893f-4754d1367274.");
})();
```
And we are granted this message after letting the game play through the hard version:
![success](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/holidayhackherosuccess.png "success response")

**Thanks for reading!**
{: style="text-align: center;"}
