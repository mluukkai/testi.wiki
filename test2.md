## 7

Aloitetaan erottamalla <code>Laji</code> omaksi luokakseen:

```java
public class Laji {
    private String nimi;
    private String tiedot;
    private String nimiLatinaksi;

    public Laji(String laji, String lajinTiedot, String lajiLatinaksi) {
        this.nimi = laji;
        this.tiedot = lajinTiedot;
        this.nimiLatinaksi = lajiLatinaksi;
    }

    @Override
    public String toString() {
        return nimi+", "+nimiLatinaksi;
    }
    
}
```

Myös yhden hetken sijainti on syytä kuvat oman luokan avulla:

```java
public class Piste {
    private int x;
    private int y;

    public Piste(int x, int y) {
        this.x = x;
        this.y = y;
    }

    public int getX() {
        return x;
    }

    public int y() {
        return y;
    }
    
    public double etaisyys(Piste p){
        int dx = x-p.x;
        int dy = y-p.y;
        return Math.sqrt(dx*dx+dy*dy);
    }
}
```

Kahden pisteen välisen etäisyden vertaaminen kuuluu loogiseti luokan vastuisiin.

Luokka <code>Lintu</code> on nyt seuraava:

```java
public class Lintu {
    private int tunnus;
    private String nimi;
    private Laji laji;
    private List<Piste> pisteet;
    
    public Lintu(int tunnus, String nimi, String laji, String lajinTiedot, String lajiLatinaksi) {
        this.tunnus = tunnus;
        this.nimi = nimi;
        this.laji = new Laji(laji, lajinTiedot, lajiLatinaksi);
        this.pisteet = new ArrayList<>();
    }
 
    public int getTunnus() {
        return tunnus;
    }
    
    public void lisaaPiste(Piste p){
        pisteet.add(p);
    }    
           
    public double liikuttuMatka() {
        int matka = 0;
        for (int i = 0; i < pisteet.size()-1; i++) {
            matka += pisteet.get(i).etaisyys(pisteet.get(i+1));
        }
        
        return matka;
    }    
        
    public Piste etelaisinPiste() {
        List<Piste> pisteetJarjestyksessa = new ArrayList<>(pisteet);
        pisteetJarjestyksessa.sort((p1, p2)-> p1.y()-p2.y());
        return pisteetJarjestyksessa.get(0);
    } 
    
    public Piste pohjoisinPiste(){
        List<Piste> pisteetJarjestyksessa = new ArrayList<>(pisteet);
        pisteetJarjestyksessa.sort((p1, p2)-> p2.y()-p1.y());
        return pisteetJarjestyksessa.get(0);
    }
 
    @Override
    public String toString() {
        return nimi+ " ("+laji+") havaintopisteitä "+pisteet.size()+ " kpl";
    }
}
```

Eteläisin ja pohjoisin piste selvitetään ottamalla kopio kaikista linnun sijainteina olevista pisteistä, järjestämällä ne sopivaan järjestykseen ja ottamalla ensimmäinen järjestyksessä oleva piste.

Järjestäminen on tehty antamalla listan metodille <code>sort</code> [lambda-lausekkeena](http://www.cs.helsinki.fi/group/java/s15-materiaali/viikko14/#erilaisista_ohjelmointiparadigmoista_ja_deklaratiivisesta_ohjelmoinnista) määritelty vertailija:

```java
pisteetJarjestyksessa.sort((p1, p2)-> p1.y()-p2.y());
```

Vanhalla Javalla sama olisi saatu aikaan luomalla järjestämistä varten Comparator-luokka

```java
EtelaEnsin implements Comparator<Piste> {
  @override
  public int compareTo(Piste p1, Piste p2) {
     return p1.y()-p2.y()
  }
}
```

ja kutsumalla

```java
Collections.sort(pisteetJarjestyksessa, new EtelaEnsin());
```

Edellistä on mahdollista vielä siistiä hieman luomalla "geneerinen" sijaintien järjestäjä, jota <code>etelaisinPiste</code> ja <code>pohjoisinPiste</code> kutsuvat antaen parametriksi sopivan järjestäjän:

```java
public class Lintu {
    private int tunnus;
    private String nimi;
    private Laji laji;
    private List<Piste> pisteet;
    
    public Lintu(int tunnus, String nimi, String laji, String lajinTiedot, String lajiLatinaksi) {
        this.tunnus = tunnus;
        this.nimi = nimi;
        this.laji = new Laji(laji, lajinTiedot, lajiLatinaksi);
        this.pisteet = new ArrayList<>();
    }
 
    public int getTunnus() {
        return tunnus;
    }
    
    public void lisaaPiste(Piste p){
        pisteet.add(p);
    }    
           
    public double liikuttuMatka() {
        int matka = 0;
        for (int i = 0; i < pisteet.size()-1; i++) {
            matka += pisteet.get(i).etaisyys(pisteet.get(i+1));
        }
        
        return matka;
    }    
    
    public Piste etelaisinPiste() {
        return ensimmainenJarjestyksessa((p1, p2)-> p1.y()-p2.y());
    } 
    
    public Piste pohjoisinPiste(){
        return ensimmainenJarjestyksessa((p1, p2)-> p2.y()-p1.y());
    } 

    @Override
    public String toString() {
        return nimi+ " ("+laji+") havaintopisteitä "+pisteet.size()+ " kpl";
    }
    
    private Piste ensimmainenJarjestyksessa(Comparator<Piste> vertailija){
        List<Piste> pisteetJarjestyksessa = new ArrayList<>(pisteet);
        pisteetJarjestyksessa.sort(vertailija);
        return pisteetJarjestyksessa.get(0);
    }    
       
```

Luokka <code>Seuranta</code>: 


```java
public class Seuranta {
    List<Lintu> linnut;

    public Seuranta() {
        this.linnut = new ArrayList<>();
    }
     
    public void lisaaLintu(int tunnus, String nimi, String laji, String lajiLatinaksi, String lajinTiedot){
        if ( haeLintu(tunnus)!=null ) {
            throw new IllegalArgumentException();
        }
        
        linnut.add(new Lintu(tunnus, nimi, laji, lajinTiedot, lajiLatinaksi));
    }
    
    public void lisaaPisteet(int linnunTunnus, int[] xKordinaatit, int[] yKordinaatit){
        for (int i = 0; i < yKordinaatit.length; i++) {
            lisaaPiste(linnunTunnus, xKordinaatit[i], yKordinaatit[i]);
        }
    }

    public void lisaaPiste(int linnunTunnus, int x, int y){
        haeLintu(linnunTunnus).lisaaPiste(new Piste(x, y));      
    }
 
    public Lintu etelaisinVierailu() {
        return ensimmainenJarjestyksessa((l1, l2)->l1.etelaisinPiste().y()-l2.etelaisinPiste().y());
    }
         
    public Lintu pohjoisinVierailu() {
        return ensimmainenJarjestyksessa((l1, l2)->l2.pohjoisinPiste().y()-l1.pohjoisinPiste().y());
    }
            
    public Lintu pisimmanMatkanLiikkunut() {
        return ensimmainenJarjestyksessa((l1, l2) -> (int)(l2.liikuttuMatka()-l1.liikuttuMatka()));
    } 
 
    private Lintu ensimmainenJarjestyksessa(Comparator<Lintu> vertailija) {
        List<Lintu> linnutJarjestyksessa = new ArrayList<>(this.linnut);
        linnutJarjestyksessa.sort(vertailija);
        return linnutJarjestyksessa.get(0);
    }    
    
    private Lintu haeLintu(int tunnus){
        for (Lintu lintu : linnut) {
            if ( lintu.getTunnus()==tunnus) {
                return lintu;
            }
        }        
        return null;
    }      
}

```

Luokkakaavio ![](http://yuml.me/6d786986)

Teknisesti ottaen Linnun ja Lajin välille olisi ehkä kuulunut salmiakki, sillä koodissa Lintu luo Lajin. Toisaalta on loogisempaa ajatella, että vaikka ohjelmassa olisi useita esim. lajia _Lokki_ edustavia olioita, ne kuitenkin kaikki kuvaisivat samaa lajia, ja olisivat käsitteellisesti ottaen "sama" olio. Tällöin Lajin ja Linnun välille olisi yhden suhde moneen -yhteys:

![](http://yuml.me/158af0fe)  