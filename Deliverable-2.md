# LessPass
LessPass is a free (libre) password manager that achieves higher security than competing password managers while being available for free to everyone for free. It achieves this security by being stateless. That is, rather than storing a user's passwords remotely, it generates the user's passwords based a three parameters: the website/service, the username/email, and a master password. The same master password can be used across all of a user's logins, exactly like other managers, because the three parameters are hashed to create each password. Other parameters can be passed to specify password length, caps, etc.

# Project Structure
LessPass is a comprehensive project with a core library that serves web, web extension, mobile, and command line interfaces. It is made with node.js, but some of the interfaces use Django or React.

# Test Plan
Both the core and the interfaces have existing unit tests. However, in select areas, shortcomings can be found with the existing tests. The plan is to modify bad tests as well as add more comprehensive tests.

# Cases
### Clipboard
This is a test of the CLI, which simply takes in the params and gives an output, except in a few cases like this one:
``` javascript
test("options can be before parameters", async t => {
  const { stdout } = await execa("./cli.js", [
    "-C",
    "lesspass.com",
    "contact@lesspass.com",
    "password"
  ]);
  t.is(stdout, "Copied to clipboard");
});
```
It's possible to pass a param to put the generated password directly onto the clipboard, but all this tests is that "Copied to clipboard" was printed! Clipboards need very extensive testing, because each operating system implements clipboards in different ways, making the tests system dependant. Another reason testing the clipboard is difficult is because it can't be isolated. e.g. how could a test account for a user copying something while the test runs in the background? There are several tests involving the clipboard, and they most likely all need complete rewrites. Also, they probably need to be rewritten for each operating system. Sending the password directly to the clipboard is important because the only alternative on the CLI is printing it, which is obviously problematic.

### Password rendering
For LessPass, making a password is a 2-step process. First, the parameters are encrypted and hashed. Then, the result of the first step is used to make a password that holds up to the options given by the user. This is called password rendering. The password rendering file only has a few tests, and only tests on one set of parameters.