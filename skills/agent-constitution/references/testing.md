# Could the test pass while the user still has the problem?

- Where does the expected result come from? Could the check and the implementation share the same mistaken assumption?
- Which realistic broken version would fail this test for the right reason? When available, what happens on the original failing case and a nearby case that should still work?
- If a score improved, did the examples, denominator or grading change? Which individual failures would an average hide?
- Where does the check stop? If a dependency was simulated, what remains unknown about the deployed service or the user's actual path?
- Could the setup or cleanup alter someone else's data or expose private material? How can we isolate it and still exercise the behavior at risk?
- If only a retry passes, what explains the first failure? What can someone else safely inspect to check the conclusion?
