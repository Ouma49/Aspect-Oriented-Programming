# Mise en œuvre de la Programmation Orientée Aspect : Comparaison AspectJ et Spring AOP

**Rapport Technique**  
*Synthèse des concepts et démonstrations pratiques*

---

## 1. Introduction et Concepts Fondamentaux

### 1.1 Le besoin de l'AOP

Dans le développement d'applications d'entreprise, les développeurs font face à un défi récurrent : la **séparation des préoccupations** (Separation of Concerns). Les applications modernes doivent gérer deux types d'exigences distinctes :

- **Exigences fonctionnelles (métier)** : La logique métier propre à l'application (gestion de comptes bancaires, traitement de commandes, etc.)
- **Exigences techniques (transversales)** : Journalisation, sécurité, gestion des transactions, gestion des erreurs, etc.

Le problème majeur est que ces préoccupations techniques **traversent** l'ensemble de l'application et se retrouvent dispersées dans de nombreuses classes métier. Cette dispersion entraîne :

- **Code dupliqué** : Les mêmes instructions de logging ou de sécurité sont répétées partout
- **Maintenance difficile** : Modifier une règle de sécurité nécessite de toucher à de nombreux fichiers
- **Code métier pollué** : La logique métier est noyée dans du code technique
- **Impossibilité de modifier du code legacy** : On ne peut pas ajouter de nouvelles fonctionnalités sans modifier le code source existant

La **Programmation Orientée Aspect (AOP)** propose une solution élégante : **extraire ces préoccupations transversales dans des modules séparés appelés "Aspects"**, qui sont ensuite "tissés" (woven) dans le code métier de manière transparente.

### 1.2 Le Tissage (Weaving)

Le **tissage** est le processus par lequel les aspects sont intégrés au code métier. Il existe deux approches principales :

#### Tissage Statique (Compile-time Weaving)
Le code des aspects est intégré directement dans le bytecode des classes métier **lors de la compilation**. Le fichier `.class` final contient déjà le code métier enrichi par les aspects.

- **Avantage** : Performance optimale (pas de surcharge à l'exécution)
- **Inconvénient** : Nécessite un compilateur spécifique (ajc pour AspectJ)
- **Représentant** : **AspectJ**

#### Tissage Dynamique (Runtime Weaving)
Les aspects sont appliqués **à l'exécution** via la création de proxies dynamiques qui s'intercalent entre l'appelant et l'objet métier réel.

- **Avantage** : Intégration simple dans l'écosystème Spring, pas de compilateur spécial
- **Inconvénient** : Légère surcharge à l'exécution, limité aux méthodes publiques
- **Représentant** : **Spring AOP**

---

## 2. Partie 1 : L'approche AspectJ (Tissage statique)

### 2.1 Configuration et Outillage

AspectJ nécessite une configuration Maven spécifique pour activer le tissage à la compilation :

```xml
<dependencies>
    <dependency>
        <groupId>org.aspectj</groupId>
        <artifactId>aspectjrt</artifactId>
        <version>1.9.19</version>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.codehaus.mojo</groupId>
            <artifactId>aspectj-maven-plugin</artifactId>
            <version>1.14.0</version>
            <configuration>
                <complianceLevel>17</complianceLevel>
                <showWeaveInfo>true</showWeaveInfo>
            </configuration>
            <executions>
                <execution>
                    <goals>
                        <goal>compile</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

**Point clé** : Le plugin `aspectj-maven-plugin` remplace le compilateur Java standard (`javac`) par le compilateur AspectJ (`ajc`). C'est ce compilateur qui effectue le tissage en intégrant le code des aspects dans les classes métier.

### 2.2 Cas Pratique : Gestion de Comptes Bancaires

#### Architecture de l'application métier

L'application est composée de trois couches :

**1. Modèle métier** : Classe `Compte`
```java
public class Compte {
    private Long code;
    private double solde;
    
    // Constructeurs, getters, setters, toString()
}
```

**2. Interface métier** : `IMetierBanque`
```java
public interface IMetierBanque {
    void addCompte(Compte cp);
    void verser(Long code, double montant);
    void retirer(Long code, double montant);
    Compte consulter(Long code);
}
```

**3. Implémentation** : `MetierBanqueImpl`
```java
public class MetierBanqueImpl implements IMetierBanque {
    private Map<Long, Compte> comptes = new HashMap<>();
    
    @Override
    public void retirer(Long code, double montant) {
        Compte compte = comptes.get(code);
        if (compte != null) {
            compte.setSolde(compte.getSolde() - montant);
            System.out.println("Retrait effectué. Nouveau solde : " + compte.getSolde());
        }
    }
}
```

**Faille intentionnelle** : La méthode `retirer()` ne vérifie pas si le solde est suffisant avant de débiter le compte. Cette faille sera corrigée par un aspect **sans modifier le code source**.

### 2.3 Mise en œuvre des Aspects

#### 2.3.1 Aspect de Journalisation (LogAspect)

Cet aspect mesure et affiche la durée d'exécution de toutes les méthodes métier :

```java
@Aspect
public class LogAspect {

    @Pointcut("execution(* ma.enset.banking.service.*.*(..))")
    public void serviceLayer() {}

    @Around("serviceLayer()")
    public Object log(ProceedingJoinPoint joinPoint) throws Throwable {
        String methodName = joinPoint.getSignature().getName();
        
        System.out.println("[LOG] Avant l'exécution de la méthode : " + methodName);
        
        long t1 = System.currentTimeMillis();
        Object result = joinPoint.proceed();
        long t2 = System.currentTimeMillis();
        
        System.out.println("[LOG] Après l'exécution de la méthode : " + methodName);
        System.out.println("[LOG] Durée d'exécution : " + (t2 - t1) + " ms");
        
        return result;
    }
}
```

**Concepts techniques** :
- **`@Pointcut`** : Définit une expression qui cible les méthodes à intercepter
- **`execution(* ma.enset.banking.service.*.*(..))`** : Cible toutes les méthodes de tous les types du package `service`
- **`@Around`** : Advice qui s'exécute autour de la méthode (avant et après)
- **`ProceedingJoinPoint`** : Permet d'appeler `proceed()` pour exécuter la méthode réelle

#### 2.3.2 Aspect de Patch Métier (PatchRetraitAspect)

**C'est l'exemple le plus puissant de l'AOP** : corriger un bug dans du code legacy sans le modifier.

```java
@Aspect
public class PatchRetraitAspect {

    @Around("execution(* ma.enset.banking.service.IMetierBanque.retirer(..)) && args(code, montant)")
    public Object patchRetrait(ProceedingJoinPoint joinPoint, Long code, double montant) throws Throwable {
        System.out.println("[PATCH] Interception de la méthode retirer()");
        System.out.println("[PATCH] Vérification du solde avant retrait...");
        
        IMetierBanque metier = (IMetierBanque) joinPoint.getTarget();
        Compte compte = metier.consulter(code);
        
        if (compte == null) {
            System.out.println("[PATCH] Compte introuvable, abandon du retrait");
            return null;
        }
        
        if (compte.getSolde() < montant) {
            System.out.println("[PATCH] ERREUR : Solde insuffisant !");
            System.out.println("[PATCH] Solde actuel : " + compte.getSolde() + " | Montant demandé : " + montant);
            throw new RuntimeException("Solde insuffisant pour effectuer ce retrait");
        }
        
        System.out.println("[PATCH] Solde suffisant, autorisation du retrait");
        
        return joinPoint.proceed();
    }
}
```

**Analyse détaillée** :

1. **Pointcut précis** : `execution(* ma.enset.banking.service.IMetierBanque.retirer(..))` cible uniquement la méthode `retirer()`
2. **Récupération des arguments** : `args(code, montant)` permet d'accéder aux paramètres de la méthode
3. **Accès à l'instance métier** : `joinPoint.getTarget()` récupère l'objet `MetierBanqueImpl`
4. **Logique de correction** : 
   - Consultation du compte pour vérifier le solde
   - Si `solde < montant` → Exception levée, la méthode originale n'est **jamais exécutée**
   - Sinon → `proceed()` exécute la méthode originale

**Résultat** : Le bug est corrigé sans toucher une seule ligne de `MetierBanqueImpl.java`. C'est la démonstration parfaite de la puissance de l'AOP.

#### 2.3.3 Aspect de Sécurité (SecurityAspect)

Cet aspect demande une authentification au démarrage de l'application :

```java
@Aspect
public class SecurityAspect {

    @Pointcut("execution(* ma.enset.banking.Application.main(..))")
    public void applicationStart() {}

    @Around("applicationStart()")
    public Object authenticate(ProceedingJoinPoint joinPoint) throws Throwable {
        System.out.println("╔════════════════════════════════════════╗");
        System.out.println("║   AUTHENTIFICATION REQUISE             ║");
        System.out.println("╚════════════════════════════════════════╝");
        
        Scanner scanner = new Scanner(System.in);
        
        System.out.print("Username : ");
        String username = scanner.nextLine();
        
        System.out.print("Password : ");
        String password = scanner.nextLine();
        
        if ("root".equals(username) && "1234".equals(password)) {
            System.out.println("\n✓ Authentification réussie ! Bienvenue " + username);
            System.out.println("Démarrage de l'application...\n");
            
            return joinPoint.proceed();
        } else {
            System.out.println("\n✗ ACCÈS REFUSÉ : Credentials invalides !");
            System.out.println("L'application ne peut pas démarrer.");
            
            throw new SecurityException("Access Denied: Invalid credentials");
        }
    }
}
```

**Particularité** : Cet aspect cible la méthode `main()`, démontrant qu'AspectJ peut intercepter n'importe quelle méthode, même statique.

---

## 3. Partie 2 : L'approche Spring AOP (Proxy Dynamique)

### 3.1 Architecture et Principe du Proxy Dynamique

Spring AOP fonctionne différemment d'AspectJ. Au lieu de modifier le bytecode à la compilation, Spring crée des **proxies dynamiques** à l'exécution :

```
Client → Proxy (créé par Spring) → Objet Métier Réel
         ↑
         Aspects appliqués ici
```

Lorsqu'un client appelle `metier.process()`, il appelle en réalité le proxy qui :
1. Exécute les aspects (logging, sécurité)
2. Appelle la méthode réelle sur l'objet métier
3. Retourne le résultat

**Types de proxies** :
- **Proxy JDK** : Si l'objet implémente une interface
- **Proxy CGLIB** : Si l'objet est une classe concrète

### 3.2 Configuration Spring

La configuration repose sur l'annotation `@EnableAspectJAutoProxy` :

```java
@Configuration
@ComponentScan(basePackages = "ma.enset")
@EnableAspectJAutoProxy
public class AppConfig {
}
```

**Dépendances Maven** :
```xml
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>6.0.11</version>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-aop</artifactId>
        <version>6.0.11</version>
    </dependency>
    <dependency>
        <groupId>org.aspectj</groupId>
        <artifactId>aspectjweaver</artifactId>
        <version>1.9.19</version>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

**Point clé** : Pas besoin du plugin `aspectj-maven-plugin`. Le compilateur Java standard (`javac`) suffit car le tissage se fait au runtime.

### 3.3 Cas Pratique : Service Métier et Annotations

#### 3.3.1 Annotations Personnalisées

Spring AOP favorise l'utilisation d'**annotations personnalisées** pour marquer les méthodes à intercepter.

**Annotation @Log** :
```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Log {
}
```

**Annotation @SecuredByAspect** :
```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface SecuredByAspect {
    String[] roles() default {};
}
```

#### 3.3.2 Service Métier

```java
@Service
public class MetierImpl implements IMetier {

    @Log
    @SecuredByAspect(roles = {"USER", "ADMIN"})
    @Override
    public void process() {
        System.out.println(">>> Exécution de la méthode process() - Traitement métier en cours...");
    }

    @Log
    @SecuredByAspect(roles = {"ADMIN"})
    @Override
    public double compute() {
        System.out.println(">>> Exécution de la méthode compute() - Calcul en cours...");
        double result = Math.random() * 100;
        System.out.println(">>> Résultat du calcul : " + result);
        return result;
    }
}
```

**Avantage** : Les annotations rendent explicite le fait qu'une méthode est loggée ou sécurisée, améliorant la lisibilité.

#### 3.3.3 Aspect de Journalisation par Annotation

```java
@Component
@Aspect
public class LogAspect {

    @Around("@annotation(ma.enset.annotations.Log)")
    public Object log(ProceedingJoinPoint joinPoint) throws Throwable {
        String methodName = joinPoint.getSignature().getName();
        
        System.out.println("\n[LOG ASPECT] ════════════════════════════════");
        System.out.println("[LOG ASPECT] Méthode appelée : " + methodName);
        System.out.println("[LOG ASPECT] Classe : " + joinPoint.getTarget().getClass().getSimpleName());
        
        Object result = joinPoint.proceed();
        
        System.out.println("[LOG ASPECT] Méthode terminée : " + methodName);
        System.out.println("[LOG ASPECT] ════════════════════════════════\n");
        
        return result;
    }
}
```

**Différence avec AspectJ** : Le pointcut `@annotation(ma.enset.annotations.Log)` cible uniquement les méthodes annotées avec `@Log`, au lieu de cibler toutes les méthodes d'un package.

#### 3.3.4 Sécurité et Gestion des Rôles

**SecurityContext** : Simule un contexte de sécurité statique
```java
public class SecurityContext {
    private static String username;
    private static String[] roles;

    public static void authenticate(String username, String password, String[] roles) {
        SecurityContext.username = username;
        SecurityContext.roles = roles;
        System.out.println("✓ Utilisateur authentifié : " + username);
        System.out.println("✓ Rôles attribués : " + Arrays.toString(roles));
    }

    public static boolean hasRole(String role) {
        if (roles == null) {
            return false;
        }
        for (String r : roles) {
            if (r.equals(role)) {
                return true;
            }
        }
        return false;
    }
}
```

**AuthorizationAspect** : Vérifie les autorisations avant d'exécuter une méthode

```java
@Component
@Aspect
public class AuthorizationAspect {

    @Around("@annotation(ma.enset.annotations.SecuredByAspect)")
    public Object checkAuthorization(ProceedingJoinPoint joinPoint) throws Throwable {
        MethodSignature signature = (MethodSignature) joinPoint.getSignature();
        Method method = signature.getMethod();
        
        SecuredByAspect securedAnnotation = method.getAnnotation(SecuredByAspect.class);
        String[] requiredRoles = securedAnnotation.roles();
        
        System.out.println("\n[AUTHORIZATION ASPECT] ══════════════════════");
        System.out.println("[AUTHORIZATION ASPECT] Vérification des autorisations...");
        System.out.println("[AUTHORIZATION ASPECT] Méthode : " + method.getName());
        System.out.print("[AUTHORIZATION ASPECT] Rôles requis : ");
        for (String role : requiredRoles) {
            System.out.print(role + " ");
        }
        System.out.println();
        System.out.println("[AUTHORIZATION ASPECT] Utilisateur : " + SecurityContext.getUsername());
        
        boolean authorized = false;
        for (String role : requiredRoles) {
            if (SecurityContext.hasRole(role)) {
                authorized = true;
                System.out.println("[AUTHORIZATION ASPECT] ✓ Rôle trouvé : " + role);
                break;
            }
        }
        
        if (!authorized) {
            System.out.println("[AUTHORIZATION ASPECT] ✗ ACCÈS REFUSÉ : Rôle insuffisant");
            System.out.println("[AUTHORIZATION ASPECT] ══════════════════════\n");
            throw new RuntimeException("Not Authorized: User does not have required role");
        }
        
        System.out.println("[AUTHORIZATION ASPECT] ✓ ACCÈS AUTORISÉ");
        System.out.println("[AUTHORIZATION ASPECT] ══════════════════════\n");
        
        return joinPoint.proceed();
    }
}
```

**Analyse détaillée** :

1. **Récupération de l'annotation** : `method.getAnnotation(SecuredByAspect.class)` permet d'accéder aux métadonnées de l'annotation
2. **Extraction des rôles requis** : `securedAnnotation.roles()` récupère le tableau de rôles
3. **Vérification** : Boucle sur les rôles requis et vérifie si l'utilisateur en possède au moins un via `SecurityContext.hasRole()`
4. **Décision** :
   - Si autorisé → `proceed()` exécute la méthode
   - Sinon → Exception levée, la méthode n'est jamais exécutée

**Exemple d'utilisation** :
```java
public static void main(String[] args) {
    ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
    IMetier metier = context.getBean(IMetier.class);
    
    SecurityContext.authenticate("alice", "pass123", new String[]{"USER"});
    
    metier.process();
    
    try {
        metier.compute();
    } catch (RuntimeException e) {
        System.out.println("✗ Erreur : " + e.getMessage());
    }
}
```

**Résultat** :
- `process()` s'exécute (requiert USER ou ADMIN, alice a USER)
- `compute()` est bloqué (requiert ADMIN, alice n'a que USER)

---

## 4. Conclusion : Comparaison des Approches

### 4.1 Tableau Comparatif

| Critère | AspectJ | Spring AOP |
|---------|---------|------------|
| **Tissage** | Statique (compile-time) | Dynamique (runtime) |
| **Compilateur** | ajc (AspectJ Compiler) | javac (standard) |
| **Performance** | Excellente (pas de surcharge runtime) | Légère surcharge (création de proxies) |
| **Cibles** | Toutes méthodes, constructeurs, champs | Méthodes publiques uniquement |
| **Intégration** | Indépendant de Spring | Nécessite Spring IoC |
| **Complexité** | Configuration Maven complexe | Simple avec annotations |
| **Pointcuts** | Très puissants et flexibles | Limités aux méthodes |
| **Use Case** | Modifier du code legacy, aspects complexes | Applications Spring, aspects simples |

### 4.2 Quand utiliser AspectJ ?

- **Modification de code legacy** : Corriger des bugs sans toucher au code source (comme le `PatchRetraitAspect`)
- **Aspects complexes** : Interception de constructeurs, modification de champs, etc.
- **Performance critique** : Pas de surcharge à l'exécution
- **Indépendance** : Application non-Spring

### 4.3 Quand utiliser Spring AOP ?

- **Applications Spring/Spring Boot** : Intégration native avec l'écosystème Spring
- **Aspects simples** : Logging, sécurité, transactions sur méthodes publiques
- **Développement rapide** : Configuration simple via annotations
- **Approche déclarative** : Annotations explicites (`@Log`, `@SecuredByAspect`)

### 4.4 Concepts Techniques Clés

**JoinPoint** : Point d'exécution dans le programme où un aspect peut être appliqué (appel de méthode, exécution de constructeur, etc.)

**ProceedingJoinPoint** : Extension de JoinPoint utilisée avec `@Around`, permet d'appeler `proceed()` pour exécuter la méthode interceptée

**Pointcut** : Expression qui définit quels JoinPoints doivent être interceptés
- AspectJ : `execution(* ma.enset.banking.service.*.*(..))`
- Spring AOP : `@annotation(ma.enset.annotations.Log)`

**Advice** : Code à exécuter à un JoinPoint
- `@Before` : Avant la méthode
- `@After` : Après la méthode
- `@Around` : Autour de la méthode (avant + après)
- `@AfterReturning` : Après retour normal
- `@AfterThrowing` : Après exception

### 4.5 Recommandations

Pour une application d'entreprise moderne :

1. **Privilégier Spring AOP** pour les aspects standards (logging, sécurité, transactions) dans un contexte Spring Boot
2. **Utiliser AspectJ** uniquement si :
   - Vous devez modifier du code legacy sans le toucher
   - Vous avez besoin d'intercepter des constructeurs ou des champs
   - Vous travaillez hors de l'écosystème Spring

3. **Approche hybride** : Spring AOP peut utiliser le weaver AspectJ (`aspectjweaver`) pour bénéficier de pointcuts plus puissants tout en restant dans Spring

---

## Annexe : Références Techniques

**Concepts mentionnés dans les démonstrations** :

- **`args(code, montant)`** : Récupère les arguments de la méthode interceptée
- **`joinPoint.getTarget()`** : Récupère l'instance de l'objet métier
- **`@EnableAspectJAutoProxy`** : Active la création de proxies dynamiques dans Spring
- **`@Retention(RUNTIME)`** : Rend l'annotation disponible à l'exécution (nécessaire pour Spring AOP)
- **`MethodSignature`** : Permet d'accéder aux métadonnées de la méthode (annotations, paramètres)

**Dépendances Maven critiques** :

- `aspectjrt` : Runtime AspectJ (pour AspectJ)
- `aspectjweaver` : Weaver pour proxies (pour Spring AOP)
- `spring-aop` : Support AOP de Spring
- `aspectj-maven-plugin` : Compilateur ajc (pour AspectJ)

---

**Conclusion finale** : La Programmation Orientée Aspect est un paradigme puissant qui permet de séparer les préoccupations transversales du code métier. AspectJ offre une solution complète et performante pour des besoins complexes, tandis que Spring AOP propose une approche pragmatique et simple pour les applications Spring. Le choix entre les deux dépend du contexte technique, des contraintes de performance et de la complexité des aspects à implémenter.
