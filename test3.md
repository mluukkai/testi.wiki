Luokalla _Lintu_ on aivan liian monta vastuuta. Aloitetaan eriyttämällä _Laji_ omaksi luokakseen:

```java
public class Laji {
    private String nimi;
    private String lajinTiedot;
    private String lajiLatinaksi;

    public Laji(String laji, String lajinTiedot, String lajiLatinaksi) {
        this.nimi = laji;
        this.lajinTiedot = lajinTiedot;
        this.lajiLatinaksi = lajiLatinaksi;
    }

    @Override
    public String toString() {
        return nimi+", "+lajiLatinaksi;
    }

}
```

Linnun sijaintien kordinaatit oli talletettu kahteen listaan, joista toinen tallensi x- ja toinen y-kordinaatit. Kyseessä on selvä _primitive obsession_, ja sijainnin tallettamista varten kannattaakin luoda oma luokka:

```java
public class Piste {
    private int x;
    private int y;

    public Piste(int x, int y) {
        this.x = x;
        this.y = y;
    }

    public int x() {
        return x;
    }

    public int y() {
        return y;
    }

    public double etaisyys(Piste p) {
        int dX = x()-p.x();
        int dY = y()-p.y();
        return Math.sqrt(dX*dX+dY*dY);        
    }
    
    @Override
    public String toString() {
        return "("+x+","+y+")";
    }
     
}
```

Kahden pisteen välisen etäisyden laskeminen kuuluu loogisesti luokan vastuisiin.

Alunperin lintu siis muisti kaikki ne pisteet joissa se oli ollut. Lintu myös sisälsi logiikan, jolla selvitettiin esim. etäläisin paikka, missä lintu on käynyt. Eriytetään tämä vastuu linnulta omaan luokkaan _Reitti_, joka nimensä mukaisesti vastaa siitä reitistä, jonka lintu on lentänyt:

```java
public class Reitti {
    private final List<Piste> pisteet;

    public Reitti() {
        pisteet = new ArrayList<>();
    }
    
    public void lisaaPiste(Piste p) {
        pisteet.add(p);
    }
    
    public Piste pohjoisinPiste() {
        return pisteet.stream().sorted((p1, p2)->p2.y()-p1.y()).findFirst().get();
    }
    
    public Piste etelaisinPiste() {
        return pisteet.stream().sorted((p1, p2)->p1.y()-p2.y()).findFirst().get();
    }
     
    public double liikuttuMatka() {
        int matka = 0;
        for (int i = 0; i < pisteet.size()-1; i++) {
            Piste p1 = pisteet.get(i);
            Piste p2 = pisteet.get(i+1);
            matka += p1.etaisyys(p2); 
        }
        
        return matka;       
    }
    
    public int pisteita(){
        return pisteet.size();
    }
}
```

Esimerkiksi eteläisimmän pisteen tunteminen kuuluu nyt reitin vastuulle. Piste saadaan selville järjestämällä kaikki reitin pisteet y-kordinaatin mukaan nousevaan järjestykseen ja valitsemalla niistä ensimmäinen. Järjestämisessä on hyödynnetty Java 8:n mukanaan tuomia ominaisuuksia. Aiheesta hieman lisää Ohjelmoinnin jatkokurssin [viikolla 14](https://www.cs.helsinki.fi/group/java/s16-materiaali/viikko14/):

```java
  pisteet.stream().sorted((p1, p2)->p1.y()-p2.y()).findFirst().get();
```

Refaktoroitu lintu on seuraavanlainen:

```java
public class Lintu {
    private final int tunnus;
    private final String nimi;
    private final Laji laji;
    private final Reitti reitti;
  
    public Lintu(int tunnus, String nimi, String laji, String lajinTiedot, String lajiLatinaksi) {
        this.tunnus = tunnus;
        this.nimi = nimi;
        this.reitti = new Reitti();
        this.laji = new Laji(laji, lajinTiedot, lajiLatinaksi);
    }
 
    public int getTunnus() {
        return tunnus;
    }
    
    public void lisaaPiste(int x, int y) {
        reitti.lisaaPiste(new Piste(x, y));
    }
    
    public void lisaaPisteet(int[] xt, int[] yt) {
        for (int i = 0; i < xt.length; i++) {
            lisaaPiste(xt[i], yt[i]);
        }
    }
    
    public double liikuttuMatka() {
        return reitti.liikuttuMatka();
    }    
    
    public Piste etelaisinPiste() {
        return reitti.etelaisinPiste();
    }
    
    public Piste pohjoisinPiste() {
        return reitti.pohjoisinPiste();
    }

    @Override
    public String toString() {
        return nimi+ " ("+laji+") havaintopisteitä "+reitti.pisteita()+ " kpl e:"+etelaisinPiste()+" p:"+pohjoisinPiste();
    }
        
}
```

Lintu siis _tuntee_ reittinsä ja lajinsa ja molemmat ovat omia olioitaan. Kun linnulle lisätään uusia sijaintipisteitä, lisää se reittioliolleen. Kun linnulta kysytään esim. sen matkustamaa matkaa, kysyy lintu matkan pituuden reittioliolta.

Nyt lintu ja sen osana olevat oliot noudattavat single responsibility -periaatetta. 

Luokka seuranta on kokenut muutaman uudistuksen: 

```java
public class Seuranta {
    List<Lintu> linnut;

    public Seuranta() {
        this.linnut = new ArrayList<>();
    }
     
    public void lisaaLintu(int tunnus, String nimi, String laji, String lajiLatinaksi, String lajinTiedot){
        if ( haeLintu(tunnus)!=null) {
            throw new IllegalArgumentException();
        }

        Lintu lintu = new Lintu(tunnus, nimi, laji, lajinTiedot, lajiLatinaksi);
        linnut.add(lintu);
    }
    
    public void lisaaPisteet(int linnunTunnus, int[] xKordinaatit, int[] yKordinaatit){
        Lintu lintu = haeLintu(linnunTunnus);
        lintu.lisaaPisteet(xKordinaatit, yKordinaatit);
    }

    public void lisaaPiste(int linnunTunnus, int x, int y){
        Lintu lintu = haeLintu(linnunTunnus);
        lintu.lisaaPiste(x, y);      
    }
      
    public Lintu etelaisinVierailu() {         
        Comparator<Lintu> etelaisinVierailu = (l1, l2)->l1.etelaisinPiste().y()-l2.etelaisinPiste().y();
        return ensimmainenKriteerilla(etelaisinVierailu);
    }    
    
    public Lintu pohjoisinVierailu() {
        Comparator<Lintu> pohjoisinVierailu = (l1, l2)->l2.pohjoisinPiste().y()-l1.pohjoisinPiste().y();
        return ensimmainenKriteerilla(pohjoisinVierailu);
    }
          
    public Lintu pisimmanMatkanLiikkunut() {
        Comparator<Lintu> pisinMatka = (l1, l2)->(int)(l2.liikuttuMatka()-l1.liikuttuMatka());
        return ensimmainenKriteerilla(pisinMatka);
    } 
    
    private Lintu ensimmainenKriteerilla(Comparator<Lintu> pohjoisinVierailu) {
        return linnut.stream().sorted(verailu).findFirst().get();
    }
    
    private Lintu haeLintu(int tunnus){
        Optional<Lintu> lintu = linnut.stream().filter(l->l.getTunnus()==tunnus).findFirst();
        if (lintu.isPresent()) {
            return lintu.get();
        }
        return null;
    }    
}
```

Alunperin luokka sisälsi toisteista koodia (duplicated code):
* linnun etsivä logiikka toistui muutamaan kertaan
* eteläisimmällä ja pohjoisimmassa käyneen sekä pisimmän matkan matkustaneen etsintälogiikka oli hyvin samanlainen, ainoastaan "parhauden" kriteeri vaihteli

Molemmista näistä on päästy eroon. Linnun etsivä logiikka on eriytetty omaan metodiin _haeLintu_. Metodi hyödyntää jälleen Java 8:n ominaisuuksia.

Reittien vertailuun perustuvien metodien yhteinen osa on eriytetty omaksi metodiksi _ensimmainenKriteerilla(Comparator&#60;Lintu&#62; verailu)_ joka saa parametrikseen vertailun suorittavan olion.

Vertailuoliot on helppo luoda Java 8:lla:

```java
    public Lintu pisimmanMatkanLiikkunut() {
        Comparator<Lintu> pisinMatka = (l1, l2)->(int)(l2.liikuttuMatka()-l1.liikuttuMatka());
        return ensimmainenKriteerilla(pisinMatka);
    } 
```