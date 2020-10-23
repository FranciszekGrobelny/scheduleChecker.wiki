### Informacje, których musiałem poszukać:
* jak robić repozytoria z użyciem JPA
* jak wysłać listę z widoku do kontrolera
* konwersja napisu z formularza na obiekt 
* findPlanById potrzebowałem w JPQL użyć LEFT JOIN Fetch a nie tylko JOIN FETCH

nwm dlaczego mimo ustawienia w pliku persistance ścieżki do widoków dostałem po pewnym czasie wyjątek i musiałem dodać ViewResolver'a.  javax.servlet.ServletException: Could not resolve view with name '/index.jsp' in servlet with name 'dispatcherServlet'