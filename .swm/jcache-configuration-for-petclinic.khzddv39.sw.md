---
title: JCache Configuration for Petclinic
---
# introduction

This document explains the cache setup in Petclinic using <SwmToken path="src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java" pos="27:17:17" line-data=" * Cache configuration intended for caches providing the JCache API. This configuration">`JCache`</SwmToken>. It answers:

1. Why use <SwmToken path="src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java" pos="27:17:17" line-data=" * Cache configuration intended for caches providing the JCache API. This configuration">`JCache`</SwmToken> and how is it enabled in the app?
2. How is the cache created and configured?
3. What configuration options are set and why?

# enabling caching and defining configuration class

Caching is enabled with the <SwmToken path="src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java" pos="32:0:1" line-data="@EnableCaching">`@EnableCaching`</SwmToken> annotation on a Spring <SwmToken path="src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java" pos="31:0:1" line-data="@Configuration(proxyBeanMethods = false)">`@Configuration`</SwmToken> class. This tells Spring to look for cache-related annotations and manage caches accordingly. The class is marked with <SwmToken path="src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java" pos="31:0:8" line-data="@Configuration(proxyBeanMethods = false)">`@Configuration(proxyBeanMethods = false)`</SwmToken> to declare it as a source of bean definitions without proxy overhead.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java" line="26">

---

This setup is the entry point for all cache-related beans and configuration in the app.

```java
/**
 * Cache configuration intended for caches providing the JCache API. This configuration
 * creates the used cache for the application and enables statistics that become
 * accessible via JMX.
 */
@Configuration(proxyBeanMethods = false)
@EnableCaching
class CacheConfiguration {
```

---

</SwmSnippet>

# creating and customizing the cache manager

A <SwmToken path="src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java" pos="36:3:3" line-data="	public JCacheManagerCustomizer petclinicCacheConfigurationCustomizer() {">`JCacheManagerCustomizer`</SwmToken> bean is defined to customize the <SwmToken path="src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java" pos="27:17:17" line-data=" * Cache configuration intended for caches providing the JCache API. This configuration">`JCache`</SwmToken> `CacheManager`. This bean creates a cache named "vets" when the cache manager is initialized. This is where the app declares which caches it needs upfront.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java" line="35">

---

The customizer uses a helper method to get the cache configuration, ensuring the cache is created with the desired settings.

```java
	@Bean
	public JCacheManagerCustomizer petclinicCacheConfigurationCustomizer() {
		return cm -> cm.createCache("vets", cacheConfiguration());
	}
```

---

</SwmSnippet>

# configuring cache properties

The cache configuration method returns a <SwmToken path="src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java" pos="50:5:5" line-data="		return new MutableConfiguration&lt;&gt;().setStatisticsEnabled(true);">`MutableConfiguration`</SwmToken> with statistics enabled. This allows runtime monitoring of cache usage via JMX.

The method comments clarify that <SwmToken path="src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java" pos="27:17:17" line-data=" * Cache configuration intended for caches providing the JCache API. This configuration">`JCache`</SwmToken>’s programmatic API offers limited config options. More advanced settings like size limits must be set through the specific <SwmToken path="src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java" pos="27:17:17" line-data=" * Cache configuration intended for caches providing the JCache API. This configuration">`JCache`</SwmToken> provider’s config files or mechanisms.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java" line="40">

---

Enabling statistics is useful for observing cache behavior without affecting core cache logic.

```java
	/**
	 * Create a simple configuration that enable statistics via the JCache programmatic
	 * configuration API.
	 * <p>
	 * Within the configuration object that is provided by the JCache API standard, there
	 * is only a very limited set of configuration options. The really relevant
	 * configuration options (like the size limit) must be set via a configuration
	 * mechanism that is provided by the selected JCache implementation.
	 */
	private javax.cache.configuration.Configuration<Object, Object> cacheConfiguration() {
		return new MutableConfiguration<>().setStatisticsEnabled(true);
	}

}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUGV0Y2xpbmljX2phdmElM0ElM0FHaXJpLVN3aW1t" repo-name="Petclinic_java"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
