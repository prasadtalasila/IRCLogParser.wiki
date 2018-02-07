## Unit Test Patterns

### Side Effects
- Avoid defining fakes/side_effects wherever possible and rather set the side_effect to iterable if we only need to ensure that correct returns are being assigned to mocked functions.
- Explicitly add return statements to function if they need to be mocked.

### Mocking print statements
- Use StringIO to redirect print statements to a python object.
- Use the captured output to compare with the expected results.
- Avoid creating a new file and performing filecmp.

