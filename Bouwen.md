### Gebouwde secties

Ik heb me vooral bezig gehouden met de header en de wrapper over de site.
https://daan645.github.io/b-rain/

### html code:
```html
<header class="theheader">
    <article class="thearticle">
        <!--header title-->
    <h1>b-RAIN</h1>
    <!--nav list-->
    <nav>
        <ul>
            <li>
                <a href="">Home</a>
            </li>
            <li>
                <a href="">Over</a>
            </li>
            <li>
                <a href="">Artikelen</a>
            </li>

            <li>
                <a href="">Contact</a>
            </li>
            <!-- darktheme button -->
                <label class="switch">
                    <input type="checkbox" onclick="themechange()">
                    <span class="slider round"></span>
                  </label>
            
        </ul>
    </nav>

    <div class="search">
        <p>
            search
        </p>
         </div>
         <section class="top-nav">
            <input id="menu-toggle" type="checkbox" />
            <label class='menu-button-container' for="menu-toggle">
            <div class='menu-button'></div>
            </label>
                <ul class="menu">
                    <li>
                        <a href="">Homer</a>
                    </li>
                    <li>
                        <a href="">Over</a>
                    </li>
                    <li>
                        <a href="">Artikelen</a>
                    </li>
                    <li>
                        <a href="">Contact</a>
                    </li>
                </ul>
            </section>
</header>
```

### css code:
 ```css
/* HEADER */
header {
  background-color: var(--white);
  position: sticky;
  top: 0;
  z-index: 99;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
}
header article {
  margin: 0 auto;
  display: flex;
  flex-direction: row;
  align-items: center;
  padding: 16px 16px;
  column-gap: 64px;
  background-color: var(--white);
  max-width: 1200px;
  justify-content: space-between;
}
header h1 {
  color: var(--blue);
  font-size: 36px;
}
header nav {
  margin-left: -20em;
}
header nav ul {
  display: flex;
  column-gap: 32px;
  padding-inline-start: 0px;
  list-style: none;
}

header nav a {
  text-decoration: none;
  color: var(--black);
  font-size: 16px;
  font-weight: 500;
}

header nav a:hover {
  color: var(--blue);
  border-bottom: #40d4fa solid 2px;
  transition: 0.2s;
  padding-bottom: 10px;
}

/* dropwdown */
/***************************************************************
                                                                            *
                Desktop view
                                                                            *
        ****************************************************************/
@media only screen and (min-width: 1000px) {
  .top-nav {
    display: none !important;
  }
  .search {
    display: block;
  }
}

/***************************************************************
                                                                   *
       mobile view, dropdown menu.
                                                                   *
       ****************************************************************/

@media only screen and (max-width: 1000px) {
  /* h1 styling */
  .menu {
    display: block;
  }
  .menu {
    column-gap: 10px;
  }
  header nav {
    display: none !important;
  }
  .search {
    display: none !important;
  }
  header h1 {
    font-size: 32px;
  }
  header article {
    column-gap: 0px;
  }
  .dark-mode-head li{
    background-color: var(--darkgrey) !important;
  }
}

/* Hamburger styling */
@import url(https://fonts.googleapis.com/css?family=Raleway);

.top-nav {
  display: flex;
  background-color: var(--blue);
  /* W3C, IE 10+/ Edge, Firefox 16+, Chrome 26+, Opera 12+, Safari 7+ */
  color: #fff;
  height: 50px;
  padding: 1em;
  margin-left: 40px;
}

.menu {
  display: flex;
  flex-direction: row;
  list-style-type: none;
  margin: 0;
  padding: 0;
}

.menu > li {
  margin: 0 1rem;
  overflow: hidden;
}

.menu-button-container {
  display: none;
  height: 100%;
  width: 30px;
  cursor: pointer;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

#menu-toggle {
  display: none;
}

.menu-button,
.menu-button::before,
.menu-button::after {
  display: block;
  background-color: #fff;
  position: absolute;
  height: 4px;
  width: 30px;
  transition: transform 400ms cubic-bezier(0.23, 1, 0.32, 1);
  border-radius: 2px;
}

.menu-button::before {
  content: "";
  margin-top: -8px;
}

.menu-button::after {
  content: "";
  margin-top: 8px;
}

#menu-toggle:checked + .menu-button-container .menu-button::before {
  margin-top: 0px;
  transform: rotate(405deg);
}

#menu-toggle:checked + .menu-button-container .menu-button {
  background: rgba(255, 255, 255, 0);
}

#menu-toggle:checked + .menu-button-container .menu-button::after {
  margin-top: 0px;
  transform: rotate(-405deg);
}

.menu-button-container {
  display: flex;
}
.menu {
  position: absolute;
  margin-top: 50px;
  left: 0;
  flex-direction: column;
  width: 100%;
  justify-content: center;
  align-items: center;
}
#menu-toggle ~ .menu li {
  height: 0;
  margin: 0;
  padding: 0;
  border: 0;
  font-family: Arial, Helvetica, sans-serif;
  transition: height 400ms cubic-bezier(0.23, 1, 0.32, 1);
}
#menu-toggle:checked ~ .menu li {
  /* border: 1px solid #333; */
  height: 3.5em;
  padding: 0.5em;
  transition: height 400ms cubic-bezier(0.23, 1, 0.32, 1);
  font-family: Arial, Helvetica, sans-serif;
  flex-direction: column;
  align-items: center;
  border-bottom: 1px solid var(--blue);
}
.menu > li {
  display: flex;
  justify-content: center;
  margin: 0;
  padding: 0.5em 0;
  width: 100%;
  color: white;
  background-color: var(--white);
}

.menu a {
  text-decoration: none;
  color: var(--black);
  font-size: 16px;
  font-weight: 500;
}
menu a:hover {
  color: var(--blue);
}
 ```
***

### Code Conventions
* 4.1.2 Gebruik classnames die een duidelijke betekenis hebben
* 4.1.3 Gebruik duidelijke class names styles
* 3.1.3 Gebruik html elementen waar ze voor bedoelt zijn
* 4.2.3 Sluit altijd je css code af met ;
* 4.3.1 Zet altijd comments als je een nieuwe block gaat stylen dus /* new block */