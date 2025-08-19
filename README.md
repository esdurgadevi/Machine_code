# Machine_code
## Question 1
<img width="480" height="582" alt="image" src="https://github.com/user-attachments/assets/15c75e8b-88ea-4de0-af5e-ef87d84738fa" />
<br>

### App.jsx

```jsx 
import "./styles.css";
import Profile from "./Profile.jsx";
import Interest from "./Interest.jsx";
import Settings from "./Settings.jsx";
import { useState, useEffect } from "react";
export default function App() {
  const [active, setActive] = useState(0);
  const [error, setError] = useState({});

  const [data, setData] = useState({
    name: "Durga",
    age: 18,
    email: "esd@gamil.com",
    interest: ["coding", "music", "movie"],
    theme: "dark",
  });
  const comp = [
    {
      name: "Profile",
      com: <Profile data={data} setData={setData} error={error} />,
      validate: () => {
        const err = {};
        if (!data.name || data.name.length < 3) {
          err.name = "Name atleast have 4 letters";
        }
        if (!data.age || data.age < 18) {
          err.age = "age must greater 18";
        }
        if (!data.email || !data.email.includes("@")) {
          err.email = "enter valid email";
        }
        setError(err);
        return err;
      },
    },
    {
      name: "Interest",
      com: <Interest data={data} setData={setData} error={error} />,
      validate: () => {
        const err = {};
        if (data.interest.length < 1) {
          err.interest = "Select atleast one";
        }
        setError(err);
        return err;
      },
    },
    {
      name: "Settings",
      com: <Settings data={data} setData={setData} />,
      validate: () => {
        const err = {};
        return err;
      },
    },
  ];
  function handleSubmit() {}
  function handlePrev() {
    const curr_err = comp[active].validate();
    if (Object.entries(curr_err).length === 0) setActive(active - 1);
  }
  function handleNext() {
    const curr_err = comp[active].validate();
    if (Object.entries(curr_err).length === 0) setActive(active + 1);
  }
  const Active_component = comp[active].com;
  return (
    <div className="App">
      <div className="container">
        {comp.map((ele, idx) => {
          return (
            <div className="con-ele" onClick={() => setActive(idx)}>
              {ele.name}
            </div>
          );
        })}
      </div>
      <div className="shown">{Active_component}</div>
      {active > 0 && <button onClick={handlePrev}>Prev</button>}
      {active < comp.length - 1 && <button onClick={handleNext}>Next</button>}
      {active === comp.length - 1 && (
        <button onClick={handleSubmit}>Submit</button>
      )}
    </div>
  );
}

```

### Interest.jsx

```jsx
function Interest({ data, setData, error }) {
  function handleChange(e) {
    setData((prev) => ({
      ...prev,
      interest: e.target.checked
        ? [...prev.interest, e.target.name]
        : prev.interest.filter((li) => li !== e.target.name),
    }));
  }

  return (
    <div>
      <h1>Interests</h1>
      <div className="containerp">
        <label>
          <input
            type="checkbox"
            name="coding"
            defaultChecked={data.interest.includes("coding")}
            onChange={handleChange}
          />
          Coding
        </label>
        <label>
          <input
            type="checkbox"
            name="dailychallenge"
            defaultChecked={data.interest.includes("dailychallenge")}
            onChange={handleChange}
          />
          Daily Challenge
        </label>
        <label>
          <input
            type="checkbox"
            name="music"
            defaultChecked={data.interest.includes("music")}
            onChange={handleChange}
          />
          Music
        </label>
        <label>
          <input
            type="checkbox"
            name="walk"
            defaultChecked={data.interest.includes("walk")}
            onChange={handleChange}
          />
          Walk
        </label>
        <label>
          <input
            type="checkbox"
            name="movie"
            defaultChecked={data.interest.includes("movie")}
            onChange={handleChange}
          />
          Movie
        </label>
      </div>
      <div className="error">{error.interest}</div>
    </div>
  );
}

export default Interest;
```

### Profile.jsx
```jsx
function Profile({ data, setData, error }) {
  function handleChange(e, item) {
    setData((prevState) => ({
      ...prevState,
      [item]: e.target.value,
    }));
  }
  return (
    <div>
      <h1>Profiles</h1>
      <div className="containerp">
        <label>
          Name :{" "}
          <input value={data.name} onChange={(e) => handleChange(e, "name")} />
        </label>
        <div className="error">{error.name}</div>
        <label>
          Age :{" "}
          <input
            value={data.age}
            type="number"
            onChange={(e) => handleChange(e, "age")}
          />
        </label>
        <div className="error">{error.age}</div>
        <label>
          Email :{" "}
          <input
            value={data.email}
            onChange={(e) => handleChange(e, "email")}
          />
        </label>
        <div className="error">{error.email}</div>
      </div>
    </div>
  );
}
export default Profile;
```
### Settings.jsx
```java
function Settings({ data, setData }) {
  function handleChange(item) {
    setData((prev) => ({
      ...prev,
      theme: item,
    }));
  }
  return (
    <div>
      <h1>Settings</h1>
      <div className="containerp">
        <label>
          <input
            type="radio"
            name="dark"
            checked={data.theme === "dark"}
            onChange={() => handleChange("dark")}
          />
          Dark
        </label>
        <label>
          <input
            type="radio"
            name="light"
            checked={data.theme === "light"}
            onChange={() => handleChange("light")}
          />
          Light
        </label>
      </div>
    </div>
  );
}

export default Settings;
```
### styles.jsx
```jsx
.App {
  font-family: sans-serif;
  text-align: center;
}
.container {
  display: flex;
}
.con-ele {
  border: 1px solid black;
  padding: 10px;
}
.con-ele:hover {
  cursor: pointer;
}

.containerp {
  display: flex;
  flex-direction: column;
}
.containerp label {
  margin-top: 15px;
}
.shown {
  width: 550px;
  height: 300px;
  border: 1px solid black;
}
.error {
  color: red;
  font-size: small;
}
```
