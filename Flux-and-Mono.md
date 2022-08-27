# Flux

   `public Flux<String> fruitsFlux(){
        return Flux.fromIterable(List.of("Mango","Apple"))
                .log();
    }`

 output

 `15:51:06.040 [main] INFO reactor.Flux.Iterable.1 - | onSubscribe([Synchronous Fuseable] FluxIterable.IterableSubscription)
15:51:06.044 [main] INFO reactor.Flux.Iterable.1 - | request(unbounded)
15:51:06.045 [main] INFO reactor.Flux.Iterable.1 - | onNext(Mango)
Mango
15:51:06.045 [main] INFO reactor.Flux.Iterable.1 - | onNext(Apple)
Apple
15:51:06.046 [main] INFO reactor.Flux.Iterable.1 - | onComplete()`

# Mono

 `public Mono<String> fruitsMono(){
        return Mono.just("Apple").log();
    }`

 output

 `15:51:06.090 [main] INFO reactor.Mono.Just.2 - | onSubscribe([Synchronous Fuseable] Operators.ScalarSubscription)
15:51:06.090 [main] INFO reactor.Mono.Just.2 - | request(unbounded)
15:51:06.090 [main] INFO reactor.Mono.Just.2 - | onNext(Apple)
Apple
15:51:06.090 [main] INFO reactor.Mono.Just.2 - | onComplete()`


