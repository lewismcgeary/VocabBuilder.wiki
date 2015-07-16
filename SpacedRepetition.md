1. GET 10 words from the Vocabulary
1.2 Word.Trickiness=0, Word.Box=0 by default
1.5 STORE in userVocabEn.sqlite (or Ru, or Fr... per language basis)
2. GIVE questions from those 10 only to QuizActivity
3. Record in column "Trickiness" whether it was a first-time correct (-1), second time correct (0), third time correct(-1)
4. When Word.Trickiness is lower than -3, Word.Box++ and GET another word from the Vocabulary (goto 1.2)
