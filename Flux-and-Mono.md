# Flux

    public Flux<String> fruitsFlux(){
         return Flux.fromIterable(List.of("Mango","Apple"))
                 .log();
       }

 output

    15:51:06.040 [main] INFO reactor.Flux.Iterable.1 - | onSubscribe([Synchronous Fuseable] FluxIterable.IterableSubscription)
    15:51:06.044 [main] INFO reactor.Flux.Iterable.1 - | request(unbounded)
    15:51:06.045 [main] INFO reactor.Flux.Iterable.1 - | onNext(Mango)
    Mango
    15:51:06.045 [main] INFO reactor.Flux.Iterable.1 - | onNext(Apple)
    Apple
    15:51:06.046 [main] INFO reactor.Flux.Iterable.1 - | onComplete()

# Mono

    public Mono<String> fruitsMono(){
        return Mono.just("Apple").log();
    }

 output

    15:51:06.090 [main] INFO reactor.Mono.Just.2 - | onSubscribe([Synchronous Fuseable] Operators.ScalarSubscription)
    15:51:06.090 [main] INFO reactor.Mono.Just.2 - | request(unbounded)
    15:51:06.090 [main] INFO reactor.Mono.Just.2 - | onNext(Apple)
    Apple
    15:51:06.090 [main] INFO reactor.Mono.Just.2 - | onComplete()

# Logging

the output is similar to the above in both Flux and Mono.

# Junit

    @Test
    public void testFlux(){
        var fruitFlux = fluxAndMonoService.fruitsFlux();

        StepVerifier.create(fruitFlux)
                .expectNext("Mango","Apple")
                .verifyComplete();
    }

     @Test
    public void testMono(){
        var fruitMono = fluxAndMonoService.fruitsMono();
        StepVerifier.create(fruitMono)
                .expectNext("Apple")
                .verifyComplete();
    }

# Operators
## Map

The Map operator is used to map the object into a different form of an object but with the same type of Flux

    public Flux<String> fruitsFluxMap(){
        return Flux.fromIterable(List.of("Mango","Apple"))
                .map(String::toUpperCase)
                .log();
    }

    @Test
    public void fruitFluxMap(){
        var fruitFlux = fluxAndMonoService.fruitsFluxMap();

        StepVerifier.create(fruitFlux)
                .expectNext("MANGO","APPLE")
                .verifyComplete();
    }

output:

    16:04:12.060 [main] DEBUG reactor.util.Loggers - Using Slf4j logging framework
    16:04:12.103 [main] INFO reactor.Flux.MapFuseable.1 - | onSubscribe([Fuseable] FluxMapFuseable.MapFuseableSubscriber)
    16:04:12.107 [main] INFO reactor.Flux.MapFuseable.1 - | request(unbounded)
    16:04:12.107 [main] INFO reactor.Flux.MapFuseable.1 - | onNext(MANGO)
    16:04:12.107 [main] INFO reactor.Flux.MapFuseable.1 - | onNext(APPLE)
    16:04:12.108 [main] INFO reactor.Flux.MapFuseable.1 - | onComplete()

## Filter
The filter executes the given predicate and filters the values based on the result. use this filter along with other operator like Map, flatMap etc.

    public Flux<String> fruitsFluxFilter(int i){
        return Flux.fromIterable(List.of("Mango","Banana"))
                .filter(s -> s.length()>i);
    }

    @Test
    public void fruitFluxFilter(){
        var fruitFlux = fluxAndMonoService.fruitsFluxFilter(5);

        StepVerifier.create(fruitFlux)
                .expectNext("Banana")
                .verifyComplete();
    }

output:

    16:07:34.162 [main] INFO reactor.Flux.FilterFuseable.1 - | onSubscribe([Fuseable] FluxFilterFuseable.FilterFuseableSubscriber)
    16:07:34.165 [main] INFO reactor.Flux.FilterFuseable.1 - | request(unbounded)
    16:07:34.166 [main] INFO reactor.Flux.FilterFuseable.1 - | onNext(Banana)
    16:07:34.166 [main] INFO reactor.Flux.FilterFuseable.1 - | onComplete()

## FlatMap
for each and every element emitted that converted into the flux of one to many. the below example convert each string into chars 
    
     public Flux<String> fruitsFluxFlatMap(){
        return Flux.fromIterable(List.of("Mango","Apple"))
                .flatMap(s -> Flux.just(s.split("")))
                .log();
     }

    @Test
    public void fruitFluxFilterMap(){
        var fruitFlux = fluxAndMonoService.fruitsFluxFilterMap(5);

        StepVerifier.create(fruitFlux)
                .expectNext("BANANA")
                .verifyComplete();
    }

output: 

    16:12:21.530 [main] INFO reactor.Flux.FlatMap.1 - onSubscribe(FluxFlatMap.FlatMapMain)
    16:12:21.534 [main] INFO reactor.Flux.FlatMap.1 - request(unbounded)
    16:12:21.536 [main] INFO reactor.Flux.FlatMap.1 - onNext(M)
    16:12:21.536 [main] INFO reactor.Flux.FlatMap.1 - onNext(a)
    16:12:21.536 [main] INFO reactor.Flux.FlatMap.1 - onNext(n)
    16:12:21.536 [main] INFO reactor.Flux.FlatMap.1 - onNext(g)
    16:12:21.536 [main] INFO reactor.Flux.FlatMap.1 - onNext(o)
    16:12:21.536 [main] INFO reactor.Flux.FlatMap.1 - onNext(A)
    16:12:21.536 [main] INFO reactor.Flux.FlatMap.1 - onNext(p)
    16:12:21.536 [main] INFO reactor.Flux.FlatMap.1 - onNext(p)
    16:12:21.536 [main] INFO reactor.Flux.FlatMap.1 - onNext(l)
    16:12:21.536 [main] INFO reactor.Flux.FlatMap.1 - onNext(e)
    16:12:21.536 [main] INFO reactor.Flux.FlatMap.1 - onComplete()
