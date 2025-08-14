# "What It Sounds Like" Music Recommendation System
![lucid flow chart](https://i.imgur.com/w58tzx0.png)

A neurologically inspired Reinforcment Learning recommendatation system, designed to model the neurological process of "liking" a song, with reinforcement feedback. Inspired by "This Is What It Sounds Like" by Ogi Ogas and Susan Rogers. My vision for this project is system that trains its priors on user input, then seeks new music based on evolutions of said priors. In other words, it would become "curious". 

In the past, the music discovery process was arduous, and thus more rewarding; we became superfans, listened to entire albums, searched through discographies and gave recommendations to friends. As technology advances, our experience with music discovery becomes vastly impersonal and algorithmically driven as we are bombarded with new music faster than we can appreciate it. 

As a recommendation system, this project would aim to make fewer, more personalized recommendations that are more tuned to personal experience. I feel current approaches to recommendation systems are very "overbearing," and this system attempts to solve that by slowing down the quantity of recommendations and increasing the quality of recommendations. Ultimately, I want this system to tell me "why" it thinks I will like a song. 


## Music Source / Input
- Could be streaming service, local files, or generated content.
- My initial thought is to download WAV files from Youtube. 

## Feature Engineering Layer

- Extracts relevant features (tempo, key, spectral features, genre tags).
    - Melodic
    - Rhythmic 
    - Lyrical 
    - Timbre 

- Encapsulated so it can be swapped without touching other layers.

## Axis Models

- Specialized models for different axes of evaluation (mood, energy, complexity).
    - Authenticity
    - Realism
    - Novelty

- Modular so you can add/remove axes without retraining everything.

## RL Agent

- Uses rewards based on historical feedback to select music.

- Chooses to explore, exploit, or change preferences.

## Response Program

- Searches for new music related to previous records.

- Collects explicit (ratings) or implicit (skip behavior) feedback.

- Accepts user media for initializing priors (playlist integration)

## Database

- Stores:

  - Extracted features

  - Axis model outputs

  - RL actions and rewards

  - User feedback

- Schema versioning for evolving data structure.

## LLM Agent

- Provides a conversational interface to:

    - Query past behavior (“What did the RL agent like last week?”)
    - Make recommendations ("You might like this")
    - Issue commands (“Try more jazz”)
    - Penalize/Reward RL agent ("I wasn't a fan of that song")

