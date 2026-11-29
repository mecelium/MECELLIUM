# MEC 35 THEORY: Single-Use Data Sessions (SUDS)

## Hacia un Modelo de Interacción Digital Basado en Datos de Uso Único

### Abstract

La arquitectura digital contemporánea se encuentra construida sobre un supuesto rara vez cuestionado: los datos utilizados para una interacción pueden convertirse en datos reutilizables para interacciones futuras.

Esta premisa ha permitido el desarrollo de sistemas altamente eficientes de personalización, recomendación y coordinación digital. Sin embargo, también ha producido una consecuencia estructural: la progresiva vinculación entre identidad, historial, perfil e interacción.

La mayoría de los enfoques contemporáneos de privacidad buscan regular esta relación mediante restricciones sobre la recopilación, almacenamiento o tratamiento posterior de la información. El presente documento explora un enfoque diferente.

Se propone el concepto de Single-Use Data Sessions (SUDS) como una arquitectura orientada a redefinir la unidad fundamental de intercambio de información digital. Bajo este modelo, los datos no son concebidos como activos reutilizables sino como autorizaciones temporales concedidas para cumplir una finalidad específica y limitada.

Una vez cumplido dicho propósito, la autorización expira y los datos asociados dejan de formar parte del contexto operativo de futuras interacciones.

La propuesta no busca reemplazar la infraestructura actual de Internet ni requiere transformaciones regulatorias previas para su adopción. Por el contrario, plantea un mecanismo mediante el cual los individuos pueden reducir progresivamente la exposición permanente de su información utilizando sistemas compatibles con la red existente.

SUDS constituye simultáneamente una propuesta arquitectónica, un marco conceptual para la soberanía digital y una hipótesis verificable sobre la posibilidad de separar identidad persistente e interacción digital.

### 1. Introducción

Internet ha evolucionado desde una red de intercambio de información hacia una infraestructura global de coordinación social, económica e institucional.

Durante este proceso, los mecanismos que inicialmente permitían identificar usuarios, autenticar sesiones y prestar servicios terminaron convergiendo en un mismo modelo operativo: la creación de identidades digitales persistentes.

Actualmente, una proporción significativa de las interacciones digitales depende de la existencia previa de una cuenta, un perfil o alguna forma de historial acumulado.

La navegación, la comunicación, las transacciones comerciales, la suscripción a servicios e incluso la participación en comunidades digitales suelen requerir la construcción progresiva de una representación permanente del usuario.

Esta evolución resultó funcional.

Los perfiles persistentes permiten personalización, recuperación de contexto, reputación, analítica y optimización de servicios.

Sin embargo, también producen un fenómeno menos evidente: la identidad digital deja de ser únicamente un mecanismo de acceso y se convierte en una fuente continua de generación de información.

Cada interacción incrementa el valor informacional del perfil.

Cada uso fortalece la capacidad de inferencia del sistema.

Cada sesión amplía la memoria disponible para futuras decisiones.

Como consecuencia, el individuo participa en una economía donde la prestación de un servicio y la expansión de su representación digital se vuelven procesos inseparables.

La presente investigación parte de una pregunta distinta:

¿Es posible construir interacciones digitales funcionales sin asumir que toda información utilizada hoy debe permanecer disponible mañana?

Esta pregunta constituye el punto de partida de Single-Use Data Sessions.

### 2. El Problema de la Persistencia

La persistencia es una característica fundamental de los sistemas de información modernos.

Bases de datos, historiales de usuario, perfiles de comportamiento, registros de actividad y modelos de recomendación dependen de la capacidad de almacenar información a través del tiempo.

Desde una perspectiva técnica, esta persistencia es deseable.

Reduce fricción.

Facilita personalización.

Permite continuidad operativa.

Incrementa eficiencia.

Sin embargo, la persistencia posee una propiedad adicional que suele recibir menor atención.

Cada dato almacenado adquiere potencial para ser reutilizado.

Cada reutilización genera nuevas correlaciones.

Cada correlación genera nuevas inferencias.

Y cada inferencia incrementa la distancia entre la información originalmente entregada por el usuario y el conocimiento efectivamente disponible para el operador del sistema.

Con el tiempo, el valor principal deja de encontrarse en los datos individuales.

Se desplaza hacia las relaciones acumuladas entre ellos.

En consecuencia, la arquitectura digital moderna no está basada únicamente en la posesión de información.

Está basada en la acumulación progresiva de contexto.

La memoria se convierte en infraestructura.

El historial se convierte en activo.

El perfil se convierte en mecanismo de coordinación.

Este fenómeno produce una consecuencia arquitectónica relevante.

La mayoría de sistemas contemporáneos asumen que la persistencia constituye la condición natural de cualquier interacción digital.

La información utilizada durante una sesión permanece disponible para la siguiente.

Y la siguiente se construye sobre la anterior.

Single-Use Data Sessions cuestiona precisamente esta premisa.

No intenta eliminar la memoria donde ésta resulte necesaria.

No intenta impedir la existencia de identidades permanentes.

Tampoco pretende negar el valor práctico de los sistemas basados en historial.

Su objetivo es más específico.

Consiste en demostrar que la persistencia no debe ser considerada el estado por defecto de toda interacción digital.

### 3. Fundamentos Teóricos

La propuesta SUDS no surge en un vacío conceptual.

Por el contrario, puede entenderse como la convergencia de varias líneas de investigación desarrolladas durante décadas en los campos de la economía de la información, la teoría institucional, la privacidad digital y la identidad soberana.

3.1 Información y Asimetría

Los trabajos de Friedrich Hayek demostraron que la información constituye un recurso distribuido imperfectamente dentro de cualquier sistema social.

Posteriormente, Kenneth Arrow y George Akerlof exploraron cómo dicha distribución desigual genera ventajas competitivas, incertidumbre y fallas de coordinación.

La economía digital amplifica este fenómeno.

La capacidad de recopilar, almacenar y correlacionar información a gran escala permite la aparición de asimetrías que no derivan únicamente del acceso a los datos, sino de la acumulación sostenida de capacidad inferencial.

Desde esta perspectiva, el problema principal no es la existencia de los datos.

Es la persistencia de las relaciones construidas alrededor de ellos.

3.2 Instituciones y Confianza

Las teorías institucionales de North y Ostrom describen las instituciones como mecanismos destinados a reducir incertidumbre dentro de sistemas complejos.

En el entorno digital moderno, gran parte de estas funciones han sido asumidas por plataformas tecnológicas.

Identidad.

Reputación.

Validación.

Coordinación.

Confianza.

Todas ellas se apoyan en mecanismos persistentes de almacenamiento de información.

SUDS explora una pregunta alternativa:

¿Puede reducirse incertidumbre sin requerir acumulación permanente de contexto personal?

3.3 Privacidad por Diseño

La evolución de los marcos regulatorios contemporáneos ha introducido principios como:

minimización de datos;

limitación de propósito;

consentimiento informado;

privacidad desde el diseño.

Estos principios representan intentos de limitar los efectos de la persistencia indiscriminada.

SUDS adopta dichos conceptos y los lleva un paso más allá.

En lugar de preguntar:

¿Cómo debe utilizarse la información una vez almacenada?

La propuesta plantea una pregunta previa:

¿Es necesario que dicha información permanezca disponible después de cumplido el propósito original?

### 4. Definición Formal de Single-Use Data Sessions

La propuesta SUDS parte de una distinción fundamental que rara vez se encuentra explícitamente formulada en la arquitectura digital contemporánea.

Los sistemas actuales suelen asumir que el acto de entregar información implica simultáneamente dos cosas:

autorización de uso;

posibilidad de conservación.

Sin embargo, ambos conceptos no son equivalentes.

Que una organización reciba autorización para utilizar un dato con un propósito determinado no implica necesariamente que deba conservarlo indefinidamente ni que pueda reutilizarlo para otros fines.

SUDS introduce una separación explícita entre ambas capacidades.

Bajo este modelo, una interacción digital no constituye una transferencia de información sino una autorización temporal de uso.

La información puede ser procesada.

El propósito puede cumplirse.

El servicio puede prestarse.

Pero la autorización asociada expira una vez alcanzado el objetivo que justificó su existencia.

4.1 Definición

Se define una Single-Use Data Session (SUDS) como:

Una unidad de interacción digital en la cual un conjunto determinado de datos es autorizado exclusivamente para una finalidad explícita, durante un contexto específico y una duración finita, perdiendo validez operativa una vez cumplido el propósito que motivó su utilización.

La característica central de SUDS no es la eliminación física de los datos.

La característica central es la expiración de la autorización.

Esto resulta importante.

Desde una perspectiva conceptual, la propuesta no gira alrededor del almacenamiento sino alrededor del derecho de uso.

La pregunta relevante deja de ser:

¿Dónde están los datos?

Y pasa a ser:

¿Sigue existiendo una autorización válida para utilizarlos?

4.2 Componentes de una Sesión SUDS

Toda sesión SUDS está compuesta por cinco elementos fundamentales.

Datos

Información necesaria para ejecutar una acción específica.

Ejemplos:

nombre temporal;

atributo verificado;

correo relay;

preferencia contextual;

criterio de búsqueda.

No existe un conjunto universal de datos.

Cada sesión utiliza únicamente la información necesaria para su propósito.

Propósito

Razón explícita que justifica la utilización de los datos.

Ejemplos:

registrarse en una comunidad;

recuperar una contraseña;

verificar mayoría de edad;

realizar una compra;

acceder a un servicio.

Sin propósito definido no existe sesión SUDS.

Autorización

Permiso concedido por el usuario para utilizar los datos exclusivamente dentro del alcance definido.

La autorización no implica transferencia de propiedad.

Tampoco implica autorización permanente.

Representa únicamente un derecho limitado de procesamiento.

Identificador de Sesión

Entidad operativa utilizada durante la interacción.

Este identificador puede o no tener relación directa con la identidad real del usuario.

Su función consiste en permitir la ejecución de la sesión sin requerir exposición innecesaria de información persistente.

Evento de Expiración

Condición que determina el cierre de la sesión.

Por ejemplo:

finalización del registro;

emisión de una credencial;

conclusión de una transacción;

vencimiento temporal.

Una vez producido el evento de expiración, la autorización asociada deja de existir.

### 5. El Cambio de Paradigma

La mayoría de propuestas de privacidad buscan regular el comportamiento de quienes reciben los datos.

SUDS se origina desde otra perspectiva.

Su pregunta fundamental no es:

¿Cómo deben comportarse los sistemas una vez obtienen información?

La pregunta es:

¿Por qué asumimos que toda interacción requiere la creación de una identidad persistente?

Esta diferencia parece menor.

Sin embargo modifica completamente la arquitectura resultante.

5.1 El Paradigma Dominante

La mayoría de los servicios digitales contemporáneos operan mediante una secuencia relativamente estable.

Persona

↓

Identidad

↓

Cuenta

↓

Perfil

↓

Servicio

La identidad persistente constituye el punto de entrada al sistema.

Toda interacción posterior se acumula alrededor de ella.

Con el tiempo surge un historial.

Posteriormente surge un perfil.

Finalmente aparecen mecanismos avanzados de inferencia y personalización.

Esta evolución no es accidental.

Es una consecuencia natural de arquitecturas orientadas a la persistencia.

5.2 El Paradigma SUDS

SUDS propone invertir dicha lógica.

Persona

↓

Propósito

↓

Autorización Temporal

↓

Identidad de Sesión

↓

Servicio

El servicio deja de depender necesariamente de una identidad persistente.

Lo único indispensable es demostrar que existe una autorización suficiente para ejecutar la acción correspondiente.

La identidad deja de ser el requisito inicial.

Se convierte en una posibilidad contextual.

5.3 El Dato como Activo versus el Dato como Autorización

Gran parte de la economía digital contemporánea interpreta los datos como activos.

Bajo esta lógica:

se recopilan;

se almacenan;

se enriquecen;

se correlacionan;

se reutilizan.

Su valor aumenta mediante acumulación.

SUDS introduce una interpretación distinta.

Los datos no son concebidos como activos.

Son concebidos como autorizaciones contextuales.

Su valor no proviene de la permanencia.

Su valor proviene de la capacidad de habilitar una acción determinada.

Una vez cumplida dicha acción, la autorización pierde relevancia operativa.

Desde esta perspectiva, conservar información indefinidamente deja de ser una consecuencia natural de la interacción.

Pasa a convertirse en una decisión específica que requiere justificación adicional.

### 6. SUDS y el Internet Actual

Una crítica frecuente a los modelos alternativos de identidad digital consiste en asumir que requieren la sustitución completa de la infraestructura existente.

SUDS no parte de dicha premisa.

La propuesta reconoce una realidad fundamental:

Internet ya existe.

Miles de millones de personas utilizan diariamente sistemas diseñados alrededor de perfiles permanentes, cuentas persistentes y registros históricos.

Por tanto, cualquier arquitectura alternativa debe ser capaz de operar dentro de ese entorno.

No fuera de él.

6.1 Compatibilidad con las Restricciones Existentes

La mayoría de sitios web no solicitan información personal porque necesariamente deseen conocer a la persona.

La solicitan porque necesitan identificar una entidad operativa.

Necesitan distinguir usuarios.

Mantener sesiones.

Aplicar permisos.

Gestionar estados.

Coordinar interacciones.

La identidad real suele utilizarse como solución a ese problema.

No necesariamente porque sea imprescindible, sino porque históricamente ha sido la opción más accesible.

SUDS introduce una observación simple:

En numerosas situaciones, el sistema requiere una entidad funcional, pero no necesariamente una identidad permanente.

Esta diferencia abre un nuevo espacio de diseño.

6.2 La Capa de Abstracción SUDS

Bajo una implementación compatible con SUDS, la interacción puede representarse de la siguiente manera:

Identidad Real

↓

SUDS Layer

↓

Identity Session

↓

Servicio Digital

La plataforma continúa funcionando.

El servicio continúa funcionando.

La sesión continúa funcionando.

Lo que cambia es la cantidad de información persistentemente expuesta por el usuario.

La identidad de sesión actúa como una interfaz operativa entre la persona y el sistema.

No reemplaza necesariamente la identidad real.

Reduce la frecuencia con la que resulta necesario revelarla.

6.3 Minimización de Exposición

Como consecuencia de esta arquitectura emerge un efecto particularmente relevante.

SUDS convierte la minimización de exposición en una propiedad estructural del sistema y no únicamente en una decisión de configuración.

El usuario puede interactuar utilizando:

alias;

identificadores temporales;

correos relay;

credenciales contextuales;

atributos verificables.

Cada interacción revela únicamente la información estrictamente necesaria para alcanzar el propósito declarado.

La pregunta deja de ser:

¿Qué información puede recopilar el sistema?

Y pasa a ser:

¿Qué información necesita realmente esta interacción para existir?

### 7. Reference Architecture

From Theory to Implementation

A conceptual framework only becomes operational when it can be translated into architecture.

For this reason, SUDS should not be understood merely as a privacy model or a governance proposal. It is a design pattern capable of being implemented across a wide variety of digital systems.

The objective is not to eliminate identities, accounts, credentials, or authentication mechanisms.

Instead, the objective is to redefine the relationship between those mechanisms and the data they consume.

Under a SUDS-compatible architecture, identity becomes contextual rather than universal, and data becomes authorization-bound rather than permanently available.

7.1 Architectural Principles

Every SUDS implementation should satisfy five core requirements.

Purpose Binding

All data must be associated with a declared purpose.

The purpose is not informational metadata.

It is an operational constraint.

The data exists because a purpose exists.

When the purpose expires, the authorization associated with the data expires as well.

Temporal Validity

Data authorization must possess a finite lifespan.

This lifespan may be defined by:

transaction completion;

credential issuance;

session termination;

elapsed time;

user revocation.

An authorization without an expiration condition ceases to be a SUDS authorization and becomes a persistent permission.

Exposure Minimization

A service should receive only the information required to complete the declared purpose.

Information that does not contribute directly to the transaction should remain outside the interaction boundary.

This principle extends the concept of data minimization from storage practices to architectural design.

Session Identity

Interactions should be performed through a context-specific identifier whenever possible.

The objective is not anonymity.

The objective is separation.

A session identifier performs a function without inheriting the entire informational history of the underlying individual.

Authorization Traceability

A system should be capable of demonstrating:

what information was authorized;

for which purpose;

during what period;

under which conditions.

The focus is not on retaining the data itself.

The focus is on retaining the legitimacy of its use.

7.2 The SUDS Interaction Model

The operational lifecycle of a Single-Use Data Session can be represented as follows:

User

↓

Purpose Declaration

↓

Data Authorization

↓

Session Identity Creation

↓

Service Execution

↓

Purpose Fulfillment

↓

Authorization Expiration

↓

Session Closure

This sequence differs fundamentally from conventional account-centric architectures.

The objective is not to build a persistent relationship first and provide a service second.

The objective is to fulfill the purpose first and determine afterward whether any continued relationship is justified.

7.3 Identity Decoupling

One of the most important consequences of SUDS is the separation between persistent identity and operational identity.

Traditional systems typically assume a direct mapping:

Person

↓

Account

↓

Service

The account gradually accumulates information.

Over time it becomes an increasingly detailed representation of the individual.

SUDS introduces an intermediate layer.

Person

↓

Authorization Layer

↓

Session Identity

↓

Service

The service interacts with the session identity.

The individual retains control over the underlying identity.

This distinction may appear subtle.

In practice, it changes the informational topology of the interaction.

The service no longer requires direct access to the complete identity graph of the user.

It only requires sufficient information to execute the authorized purpose.

7.4 Session Identity as a Digital Primitive

Current Internet architecture treats accounts as the primary organizational unit of interaction.

SUDS proposes an alternative primitive:

the session identity.

A session identity is not intended to replace a legal identity, a government credential, or a self-sovereign identifier.

Instead, it functions as an operational abstraction.

Much like a virtual machine abstracts physical hardware, a session identity abstracts the persistent digital identity of the user.

Examples include:

temporary usernames;

relay email addresses;

context-specific credentials;

ephemeral access tokens;

purpose-specific identifiers.

Each instance exists solely to fulfill a particular interaction.

### 8. SUDS in Existing Digital Environments

Compatibility Without Dependence

Many proposed privacy architectures assume the creation of entirely new ecosystems before meaningful adoption becomes possible.

SUDS takes a different approach.

The framework assumes that existing digital infrastructure will continue to exist.

Social networks will continue to exist.

Traditional websites will continue to exist.

Commercial platforms will continue to exist.

The relevant question therefore becomes:

How can users reduce permanent data exposure while operating inside existing environments?

This question is central to SUDS.

The framework is not designed for an ideal future Internet.

It is designed for the Internet that exists today.

8.1 The Exposure Problem

Most platforms request information in order to establish a stable operational entity.

The result is often a direct coupling between:

identity;

account;

history;

permissions;

service access.

Over time, this coupling produces an expanding informational footprint.

Even when individual data elements seem insignificant, the aggregate profile becomes increasingly descriptive.

The user gradually loses the ability to participate without simultaneously enriching that profile.

SUDS seeks to weaken that dependency.

8.2 The Intermediary Layer

The practical role of SUDS is not to eliminate participation.

It is to mediate participation.

Instead of exposing a persistent identity whenever a service requests information, the user may interact through a temporary identity layer.

This layer can provide:

context-specific identifiers;

temporary attributes;

relay communications;

purpose-bound credentials.

The service receives functionality.

The user reduces exposure.

Neither side is required to abandon the existing Internet.

8.3 The Incremental Transition

SUDS does not require universal adoption.

A single service can implement it.

A community can implement it.

An individual can adopt its principles through available tools.

This characteristic is significant because it transforms SUDS from a purely normative proposal into an executable architecture.

The framework can be evaluated experimentally.

Its adoption can be measured.

Its limitations can be observed.

Its assumptions can be tested.

For this reason, SUDS should be understood not only as a conceptual model but also as a falsifiable design hypothesis.

### 9. Initial Experimental Deployment

The first practical implementation of SUDS intentionally operates at minimal complexity.

The objective is not to solve digital identity.

The objective is not to solve uniqueness.

The objective is not to establish trust infrastructure.

The objective is simply to test the behavioral acceptance of the model.

The initial question is therefore:

Will users voluntarily participate in a system that explicitly limits the lifetime and scope of their data authorization?

A simple registration process provides an ideal test environment.

A participant submits information for a single declared purpose:

expression of interest.

The information is used once.

A participation credential or confirmation may be issued.

The session concludes.

No persistent profile is required.

No behavioral model is required.

No expanded identity graph is required.

The experiment does not attempt to prove the final architecture.

It attempts to verify the first assumption upon which the architecture depends:

that some users prefer purpose-bound interactions over permanent informational relationships.

### 10. Security Considerations and Threat Model

Beyond Data Retention

It would be tempting to evaluate SUDS exclusively through the lens of privacy.

Such an evaluation would be incomplete.

A framework that successfully reduces data persistence does not automatically improve security, trust, accountability, or resilience.

For this reason, SUDS should be understood as addressing a specific class of problems rather than serving as a universal solution to digital identity or information governance.

Its primary objective is to constrain the lifetime, scope, and exposure of authorized data usage.

Other security functions remain necessary.

Authentication remains necessary.

Fraud prevention remains necessary.

Access control remains necessary.

Regulatory compliance remains necessary.

SUDS alters the informational architecture within which these functions operate, but it does not eliminate the need for them.

10.1 Threat Model

The framework is designed to mitigate risks arising from excessive persistence rather than malicious computation.

The primary threats addressed by SUDS include:

Profile Accumulation

Repeated interactions contribute to increasingly detailed behavioral models.

The informational value of these models may ultimately exceed the value of the original data supplied by the user.

SUDS limits the continuity necessary for long-term profile construction.

Secondary Use Expansion

Data provided for one purpose becomes available for additional purposes.

Examples include:

recommendation systems;

marketing;

analytics;

training datasets;

behavioral prediction.

SUDS introduces explicit purpose boundaries intended to constrain this expansion.

Correlation Across Contexts

Information originating from multiple independent activities becomes linked into a unified identity graph.

Over time, this graph may reveal information never intentionally disclosed by the individual.

By introducing contextual identities, SUDS seeks to reduce unnecessary cross-context correlation.

Historical Exposure

The cumulative exposure of a user often increases even when each individual transaction appears harmless.

A service may know little during the first interaction.

After years of interaction it may know substantially more than either party originally anticipated.

SUDS challenges the assumption that historical accumulation should occur by default.

10.2 Threats Not Addressed by SUDS

Academic rigor requires equal attention to limitations.

SUDS does not solve several important problems.

Legal Identity Requirements

Certain activities require legally verifiable identity.

Examples include:

banking;

government services;

regulated financial transactions;

contractual obligations.

SUDS does not eliminate these requirements.

It only reduces unnecessary identity disclosure in contexts where legal identification is not essential.

Sybil Attacks

A user may create multiple session identities.

This problem exists independently of SUDS.

Future systems may integrate uniqueness mechanisms, personhood proofs, or reputation layers where required.

Such functions fall outside the scope of the foundational framework.

Trustworthiness of Participants

Session expiration does not guarantee honesty.

Users may still behave maliciously.

Service operators may still behave dishonestly.

Security models and governance mechanisms remain necessary.

Endpoint Compromise

If a user's device is compromised, data may be exposed before expiration occurs.

Likewise, service-side compromises can still occur during active processing.

SUDS reduces persistence-related risk but cannot eliminate operational security risks.

10.3 Security Through Expiration

Most modern security architectures focus on protection.

Encryption protects.

Authentication protects.

Authorization protects.

Monitoring protects.

SUDS introduces an additional concept:

expiration as a security primitive.

An expired authorization has no operational value.

An expired session has no operational value.

An expired identifier has no operational value.

Rather than relying exclusively on preventing access, the framework seeks to reduce the value of future access.

This represents an architectural rather than cryptographic approach to risk reduction.

### 11. Experimental Validation

From Theoretical Framework to Observable Behavior

A conceptual framework becomes meaningful only when it produces observable behavior outside theoretical discussion.

For this reason, the initial implementation of SUDS is intentionally limited in scope.

The objective is not to solve digital identity.

The objective is not to establish uniqueness.

The objective is not to provide a governance framework.

The objective is to validate the core behavioral assumption underlying the model.

That assumption can be formulated as follows:

Given the opportunity, some individuals will prefer purpose-bound and time-bound data relationships over persistent informational relationships.

Testing this assumption requires neither a new Internet nor a complete identity architecture.

It requires only a practical implementation of SUDS itself.

11.1 The SUDS Beta Experiment

The proposed initial deployment consists of a simple registration mechanism.

Participants voluntarily provide information for a single declared purpose:

expression of interest.

The interaction follows the full SUDS lifecycle:

Purpose Declaration

↓

Data Authorization

↓

Registration

↓

Confirmation

↓

Authorization Expiration

The information is used exclusively to fulfill the declared purpose.

Once fulfilled, the session concludes.

No behavioral profile is created.

No long-term informational relationship is required.

No identity infrastructure is assumed.

This implementation serves as the first real-world test of the SUDS model.

11.2 Measuring Adoption

The objective of the experiment is not to measure identity.

It is to measure willingness.

The central question becomes:

How many individuals are willing to participate in a system that explicitly limits the scope, duration, and future reuse of their authorized data?

The resulting participant base becomes the first empirical indicator of whether purpose-bound interactions possess practical value as a digital model.

This transforms SUDS from a purely conceptual proposal into a testable hypothesis.

The framework can therefore be evaluated not only through theoretical analysis but also through observed adoption behavior.

11.3 Limitations of the Initial Experiment

The first implementation intentionally avoids solving several problems.

It does not establish uniqueness.

It does not establish reputation.

It does not verify personhood.

It does not provide legal identity.

These omissions are intentional.

Introducing such mechanisms at the initial stage would obscure the fundamental question the experiment seeks to answer.

The purpose of the experiment is not to validate a complete ecosystem.

The purpose is to validate the desirability of purpose-bound interactions themselves.

### 12. Beyond SUDS: Identity and Context Separation

The present document focuses on data authorization.

However, the implications of SUDS naturally extend toward identity architecture.

If information can be contextual, temporary, and purpose-bound, a broader question emerges:

Should digital identities also be contextual rather than universally persistent?

Current digital systems tend toward identity aggregation.

Professional activity, social participation, creative work, financial activity, and legal obligations frequently become linked within a single continuously expanding identity graph.

As a result, informational separation between independent areas of life gradually disappears.

12.1 Contextual Identity

A future architecture may instead be organized around multiple independent operational identities.

Each identity would correspond to a distinct domain of activity.

Examples may include:

professional identities;

social identities;

creative identities;

financial identities;

legal identities.

These identities may remain persistent within their respective domains while minimizing unnecessary correlation across domains.

The objective is not anonymity.

The objective is compartmentalization.

The user preserves continuity while preventing automatic aggregation.

12.2 User-Controlled Correlation

Within such architectures, correlation becomes a user decision rather than a system default.

The individual may choose when identities remain connected and when they remain isolated.

This reverses one of the defining assumptions of contemporary digital systems, where correlation typically occurs automatically unless explicitly prevented.

Under a contextual identity model, separation becomes the default condition.

Correlation becomes the exceptional event.

12.3 SUDS as a Foundational Layer

Under this interpretation, SUDS should be understood as a foundational architecture rather than a complete identity system.

SUDS addresses the lifecycle of authorized data usage.

Future identity architectures may build upon the same principles to address:

continuity;

trust;

reputation;

accountability;

credential management;

selective disclosure.

In this sense, SUDS represents the first layer of a broader sovereignty-oriented digital architecture.

The governance of information precedes the governance of identity.

### 13. Conclusion

The architecture of the modern Internet has gradually converged around a common assumption:

meaningful digital interaction requires persistent informational relationships.

Accounts accumulate history.

History accumulates context.

Context accumulates inference.

Inference accumulates power.

Over time, persistence becomes the default condition of participation.

Single-Use Data Sessions challenge this assumption.

The framework proposes a different organizing principle.

Data is not treated as a permanently reusable asset.

Data is treated as a temporary authorization.

The purpose of an interaction is not to create a profile.

The purpose of an interaction is to fulfill a declared objective.

Once fulfilled, the legitimacy of continued data use expires.

This shift produces a subtle but significant change.

The central unit of digital interaction is no longer the account.

It is no longer the profile.

It is not even the data itself.

It becomes the authorization.

A purpose.

A context.

A duration.

A session.

From that foundation emerges the possibility of a new class of digital systems in which participation does not inherently require permanent exposure, and where continuity, identity, and trust may be rebuilt upon principles of intentional disclosure rather than automatic accumulation.

SUDS does not claim to solve every problem of digital identity.

It does not seek to replace the Internet.

It does not seek to eliminate persistence where persistence provides legitimate value.

Instead, it proposes a simpler question:

If a piece of information was provided for a specific purpose, why should its authorization survive beyond the completion of that purpose?

The answer to that question may determine whether the next generation of digital systems is built around accumulation, or around agency.

### References

Akerlof, G. A. (1970). The Market for Lemons: Quality Uncertainty and the Market Mechanism.

Allen, C. (2016). The Path to Self-Sovereign Identity.

Arrow, K. J. (1962). Economic Welfare and the Allocation of Resources for Invention.

Cavoukian, A. (2009). Privacy by Design: The 7 Foundational Principles.

European Union. General Data Protection Regulation (GDPR).

Hayek, F. A. (1945). The Use of Knowledge in Society.

Kleppmann, M., Wiggins, A., van Hardenberg, P., & McGranaghan, M. (2019). Local-First Software: You Own Your Data, in spite of the Cloud. [martin.kleppmann.com]

North, D. C. (1991). Institutions.

Ostrom, E. (1990). Governing the Commons.

W3C. Decentralized Identifiers (DID) v1.0.

Mayfly: Private Aggregate Insights from Ephemeral Streams of On-Device User Data. [arxiv.org]

GDPR principles relating to data minimization and purpose limitation. [gdpr-advisor.com], [legiscope.com], [usercentrics.com]

Provisional Thesis Statement

Single-Use Data Sessions (SUDS) constitute a purpose-bound interaction framework in which data is treated not as a transferable asset but as a temporary authorization whose operational legitimacy expires once its declared purpose has been fulfilled. The resulting architecture enables a practical separation between persistent identity and digital interaction while remaining compatible with the existing Internet.