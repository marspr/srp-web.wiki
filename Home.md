# Welcome to the srp-web wiki!

## Documentation
Check out the docs folder to view the documentation offline.

You can also find the documentation [online](http://martin-springwald.no-ip.org/projects/srp-web/)

## How to create accounts
    /**
     * create salt and verifier for password
     */
    function createAccount(username, password) {
      var srp = new SRP();
      srp.init();
      /**
       * create salt
       * note: this is just one way to create an appropriate salt
       */
      srp.s = srp.computeHash(srp.computeRandom().toString());
      srp.p = password;
      /**
       * compute verifier
       */
      var v = srp.computeVerifier().toString();
      return {
          username: username,
          salt: srp.s,
          verifier: v
      }
    }
    /**
     * provide a username and password
     * save username and associated salt and verifier to user store (e.g. in your database)
     */
    var account = createAccount("root", "1234");
    console.log("username:", account.username);
    console.log("salt:", account.salt);
    console.log("verifier:", account.verifier);
