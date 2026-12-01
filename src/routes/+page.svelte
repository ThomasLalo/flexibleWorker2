<script>
  import { goto } from "$app/navigation";
  import { resolve } from '$app/paths';


  let userCredential = $state("");
  let passCredential = $state("");
  let loginError = $state("");

  function login() {
    if (userCredential === 'manager' && passCredential === 'password') {
      goto(resolve('/manager'));
    } else if (userCredential === 'worker' && passCredential === 'password') {
      goto(resolve('/worker'));
    } else {
      loginError = "Invalid username or password";
    }
  }

</script>


<main>
  <form
    class="login-form"
    onsubmit={(event) => {
      event.preventDefault();
      login();
    }}
  >
    <h1>Login</h1>
    <div>
      <label for="username">Username:</label><br>
      <input bind:value={userCredential} oninput={() => loginError = ""} type="text" id="username" name="username"><br><br>
    </div>
    <div>
      <label for="password">Password:</label><br>
      <input bind:value={passCredential} oninput={() => loginError = ""} type="password" id="password" name="password"><br><br>
    </div>

    {#if loginError}
      <p class="error">{loginError}</p>
    {/if}

    <!-- <input type="button" class = "button" value="Login">  -->
    <button type="submit" class="button"> log in </button> <br>
  </form>

  <!-- temp navigation -->
  <!-- <a href="/worker">Go to worker dashboard</a> <br/> -->
  <!-- <a href="/manager">Go to manager dashboard</a> -->
  
</main>

<style>
  .login-form {
    max-width: 300px;
  margin: 0 auto;
  padding: 1rem;
  font-family: sans-serif;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;  
  }
  label {
    font-size: 1.5rem;
  }
  .error {
    color: #DE002E;
    margin: 0 0 1rem;
  }
  .button {
    font-family: sans-serif;
    font-size: 1.5rem;
    padding: 0.25rem;
    margin-bottom:0.5rem ;
  }
</style>
