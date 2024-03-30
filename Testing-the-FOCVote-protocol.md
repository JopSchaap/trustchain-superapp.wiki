# Testing the capabilities of the vote passing protocols.

To place a large number of votes one can place the following code in `FOCVoteTracker`

```kotlin
           while (RANDOM_NUMBER_OF_VOTES > 0 && voteMap["search.apk"] == null || voteMap["search.apk"]!!.size < RANDOM_NUMBER_OF_VOTES) {
                val vote = FOCVote(UUID.randomUUID().toString(), true)
                val voteNeg = FOCVote(UUID.randomUUID().toString(), false)
                val privateKey = defaultCryptoProvider.generateKey()
                Log.i("vote-tracker", "voting fake ${voteMap.size}")
                this.vote("search.apk", signVote(vote, privateKey))
                this.vote("search.apk", signVote(voteNeg, privateKey))
            }
```

Here you can replace `RANDOM_NUMBER_OF_VOTES` with the number of votes you want to create, or specify this constant somewhere in `FOCVoteTracker`

> Please note that this way of adding votes does not send push requests!