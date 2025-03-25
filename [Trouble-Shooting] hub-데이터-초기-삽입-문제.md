## **⚠️ 문제 상황**

허브 application 이 실행될 때 아래 코드를 통해 17개의 허브 데이터와 24개의 허브 연결 데이터가 들어가야 하는데 Order(1), Order(2) 를 명시해주고 @Bean 에 `@DependsOn("initHubData")` 을 넣어줬는데도 오류가 발생

- HubDataInitializer
    
    ```json
    package com.i4u.hub.infrastructure.config;
    
    import com.i4u.hub.domain.model.Hub;
    import com.i4u.hub.domain.repository.HubRepository;
    import lombok.RequiredArgsConstructor;
    import lombok.extern.slf4j.Slf4j;
    import org.springframework.boot.CommandLineRunner;
    import org.springframework.context.annotation.Bean;
    import org.springframework.context.annotation.Configuration;
    import org.springframework.core.annotation.Order;
    
    import java.util.Arrays;
    import java.util.List;
    import java.util.UUID;
    
    @Slf4j
    @Configuration
    @RequiredArgsConstructor
    @Order(1) // HubConnection 데이터가 저장되기 전에 실행되도록 순서 지정
    public class HubDataInitializer {
    
        private final HubRepository hubRepository;
    
        @Bean
        public CommandLineRunner initHubData() {
    
            UUID hub1Uuid = UUID.fromString("00000000-0000-0000-0000-000000000001");
            UUID hub2Uuid = UUID.fromString("00000000-0000-0000-0000-000000000002");
            UUID hub3Uuid = UUID.fromString("00000000-0000-0000-0000-000000000003");
            UUID hub4Uuid = UUID.fromString("00000000-0000-0000-0000-000000000004");
            UUID hub5Uuid = UUID.fromString("00000000-0000-0000-0000-000000000005");
            UUID hub6Uuid = UUID.fromString("00000000-0000-0000-0000-000000000006");
            UUID hub7Uuid = UUID.fromString("00000000-0000-0000-0000-000000000007");
            UUID hub8Uuid = UUID.fromString("00000000-0000-0000-0000-000000000008");
            UUID hub9Uuid = UUID.fromString("00000000-0000-0000-0000-000000000009");
            UUID hub10Uuid = UUID.fromString("00000000-0000-0000-0000-000000000010");
            UUID hub11Uuid = UUID.fromString("00000000-0000-0000-0000-000000000011");
            UUID hub12Uuid = UUID.fromString("00000000-0000-0000-0000-000000000012");
            UUID hub13Uuid = UUID.fromString("00000000-0000-0000-0000-000000000013");
            UUID hub14Uuid = UUID.fromString("00000000-0000-0000-0000-000000000014");
            UUID hub15Uuid = UUID.fromString("00000000-0000-0000-0000-000000000015");
            UUID hub16Uuid = UUID.fromString("00000000-0000-0000-0000-000000000016");
            UUID hub17Uuid = UUID.fromString("00000000-0000-0000-0000-000000000017");
    
            List<Hub> hublist = Arrays.asList(
                    Hub.builder().hubName("서울특별시 센터").address("서울특별시 송파구 송파대로 55")
                            .latitude(37.4742027808565).longitude(127.123621185562).managerId(hub1Uuid).build(),
                    Hub.builder().hubName("경기 북부 센터").address("경기도 고양시 덕양구 권율대로 570")
                            .latitude(37.6403771056018).longitude(126.87379545786).managerId(hub2Uuid).build(),
                    Hub.builder().hubName("경기 남부 센터").address("경기도 이천시 덕평로 257-21")
                            .latitude(37.1896213142136).longitude(127.375050006958).managerId(hub3Uuid).build(),
                    Hub.builder().hubName("부산광역시 센터").address("부산 동구 중앙대로 206")
                            .latitude(35.117605126596).longitude(129.045060216345).managerId(hub4Uuid).build(),
                    Hub.builder().hubName("대구광역시 센터").address("대구 북구 태평로 161")
                            .latitude(35.8758849492106).longitude(128.596129208483).managerId(hub5Uuid).build(),
                    Hub.builder().hubName("인천광역시 센터").address("인천 남동구 정각로 29")
                            .latitude(37.4560499608337).longitude(126.705255744089).managerId(hub6Uuid).build(),
                    Hub.builder().hubName("광주광역시 센터").address("광주 서구 내방로 111")
                            .latitude(35.1600994105234).longitude(126.851461925213).managerId(hub7Uuid).build(),
                    Hub.builder().hubName("대전광역시 센터").address("대전 서구 둔산로 100")
                            .latitude(36.3503849976553).longitude(127.384633005948).managerId(hub8Uuid).build(),
                    Hub.builder().hubName("울산광역시 센터").address("울산 남구 중앙로 201")
                            .latitude(35.5390270962011).longitude(129.311356392207).managerId(hub9Uuid).build(),
                    Hub.builder().hubName("세종특별자치시 센터").address("세종특별자치시 한누리대로 2130")
                            .latitude(36.4800579897497).longitude(127.289039408864).managerId(hub10Uuid).build(),
                    Hub.builder().hubName("강원특별자치도 센터").address("강원특별자치도 춘천시 중앙로 1")
                            .latitude(37.8800729197963).longitude(127.727907820318).managerId(hub11Uuid).build(),
                    Hub.builder().hubName("충청북도 센터").address("충북 청주시 상당구 상당로 82")
                            .latitude(36.6353867908159).longitude(127.491428436987).managerId(hub12Uuid).build(),
                    Hub.builder().hubName("충청남도 센터").address("충남 홍성군 홍북읍 충남대로 21")
                            .latitude(36.6590416999343).longitude(126.673057036952).managerId(hub13Uuid).build(),
                    Hub.builder().hubName("전북특별자치도 센터").address("전북특별자치도 전주시 완산구 효자로 225")
                            .latitude(35.8194621650578).longitude(127.106396942356).managerId(hub14Uuid).build(),
                    Hub.builder().hubName("전라남도 센터").address("전남 무안군 삼향읍 오룡길 1")
                            .latitude(34.8174727676363).longitude(126.465415935304).managerId(hub15Uuid).build(),
                    Hub.builder().hubName("경상북도 센터").address("경북 안동시 풍천면 도청대로 455")
                            .latitude(36.5761205474728).longitude(128.505722686385).managerId(hub16Uuid).build(),
                    Hub.builder().hubName("경상남도 센터").address("경남 창원시 의창구 중앙대로 300")
                            .latitude(35.2378032514675).longitude(128.691940442146).managerId(hub17Uuid).build()
            );
    
            log.info("Hub 데이터 저장");
            return args -> hubRepository.saveAll(hublist);
    
        }
    }
    ```
    
- HubConnectionDataInitializer
    
    ```json
    package com.i4u.hub.infrastructure.config;
    
    import com.i4u.hub.domain.model.Hub;
    import com.i4u.hub.domain.model.HubConnection;
    import com.i4u.hub.domain.repository.HubConnectionRepository;
    import com.i4u.hub.domain.repository.HubRepository;
    import lombok.RequiredArgsConstructor;
    import lombok.extern.slf4j.Slf4j;
    import org.springframework.boot.CommandLineRunner;
    import org.springframework.context.annotation.Bean;
    import org.springframework.context.annotation.Configuration;
    import org.springframework.context.annotation.DependsOn;
    import org.springframework.core.annotation.Order;
    
    import java.util.*;
    import java.util.stream.Collectors;
    
    @Slf4j
    @Configuration
    @RequiredArgsConstructor
    @Order(2) // Hub 데이터가 먼저 저장된 후 실행되도록 순서 지정
    public class HubConnectionDataInitializer {
    
        private final HubRepository hubRepository;
        private final HubConnectionRepository hubConnectionRepository;
    
        @Bean
        @DependsOn("initHubData")
        public CommandLineRunner initHubConnectionData() {
            return args -> {
                try {
                    log.info("Hub Connection 데이터 초기화 시작");
    
                    // 기존 데이터 확인
                    long count = hubConnectionRepository.count();
                    if (count > 0) {
                        log.info("이미 {} 개의 Hub Connection 데이터가 존재합니다. 초기화를 건너뜁니다.", count);
                        return;
                    }
    
                    List<Hub> allHubs = hubRepository.findAll();
                    if (allHubs.isEmpty()) {
                        log.warn("Hub 데이터가 존재하지 않습니다. Hub Connection 초기화를 중단합니다.");
                        return;
                    }
    
                    log.info("총 {} 개의 Hub 데이터를 읽었습니다.", allHubs.size());
    
                    Map<String, Hub> hubMap = allHubs.stream()
                            .collect(Collectors.toMap(Hub::getHubName, hub -> hub));
    
                    List<HubConnection> connections = new ArrayList<>();
    
                    // 경기 남부 센터 연결
                    addConnection(connections, hubMap, "경기 남부 센터", "경기 북부 센터", 90, 69);
                    addConnection(connections, hubMap, "경기 남부 센터", "서울특별시 센터", 52, 52);
                    addConnection(connections, hubMap, "경기 남부 센터", "인천광역시 센터", 80, 66);
                    addConnection(connections, hubMap, "경기 남부 센터", "강원특별자치도 센터", 139, 119);
                    addConnection(connections, hubMap, "경기 남부 센터", "경상북도 센터", 186, 155);
                    addConnection(connections, hubMap, "경기 남부 센터", "대전광역시 센터", 112, 96);
                    addConnection(connections, hubMap, "경기 남부 센터", "대구광역시 센터", 240, 187);
    
                    // 대전광역시 센터 연결
                    addConnection(connections, hubMap, "대전광역시 센터", "충청남도 센터", 87, 63);
                    addConnection(connections, hubMap, "대전광역시 센터", "충청북도 센터", 39, 46);
                    addConnection(connections, hubMap, "대전광역시 센터", "세종특별자치시 센터", 22, 25);
                    addConnection(connections, hubMap, "대전광역시 센터", "전북특별자치도 센터", 85, 74);
                    addConnection(connections, hubMap, "대전광역시 센터", "광주광역시 센터", 168, 113);
                    addConnection(connections, hubMap, "대전광역시 센터", "전라남도 센터", 229, 152);
                    addConnection(connections, hubMap, "대전광역시 센터", "경기 남부 센터", 110, 86);
                    addConnection(connections, hubMap, "대전광역시 센터", "대구광역시 센터", 151, 106);
    
                    // 대구광역시 센터 연결
                    addConnection(connections, hubMap, "대구광역시 센터", "경상북도 센터", 112, 74);
                    addConnection(connections, hubMap, "대구광역시 센터", "경상남도 센터", 94, 75);
                    addConnection(connections, hubMap, "대구광역시 센터", "부산광역시 센터", 112, 81);
                    addConnection(connections, hubMap, "대구광역시 센터", "울산광역시 센터", 109, 87);
                    addConnection(connections, hubMap, "대구광역시 센터", "경기 남부 센터", 235, 155);
                    addConnection(connections, hubMap, "대구광역시 센터", "대전광역시 센터", 152, 105);
    
                    // 경상북도 센터 연결
                    addConnection(connections, hubMap, "경상북도 센터", "경기 남부 센터", 200, 132);
                    addConnection(connections, hubMap, "경상북도 센터", "대구광역시 센터", 104, 75);
    
                    log.info("총 {} 개의 Hub Connection 데이터를 저장합니다.", connections.size());
                    hubConnectionRepository.saveAll(connections);
                    log.info("Hub Connection 데이터 초기화 완료");
                } catch (Exception e) {
                    log.error("Hub Connection 데이터 초기화 중 오류 발생: {}", e.getMessage(), e);
                    throw e;
                }
            };
        }
    
        private void addConnection(List<HubConnection> connections, Map<String, Hub> hubMap,
                                   String departureName, String arrivalName, Integer distance, Integer timeMinutes) {
            Hub departure = hubMap.get(departureName);
            Hub arrival = hubMap.get(arrivalName);
    
            if (departure != null && arrival != null) {
                HubConnection connection = HubConnection.builder()
                        .departureHub(departure)
                        .arrivalHub(arrival)
                        .distance(distance)
                        .hubToHubTime(timeMinutes)
                        .build();
    
                connections.add(connection);
                log.debug("연결 추가: {} → {}, 거리: {}km, 시간: {}분",
                        departureName, arrivalName, distance, timeMinutes);
            } else {
                log.warn("연결 추가 실패: {} → {}, 허브가 존재하지 않습니다.", departureName, arrivalName);
            }
        }
    }
    ```
    

허브 데이터가 존재하지않는다고 허브 연결 데이터가 들어가지않는 오류가발생

## 원인

**트랜잭션 가시성 문제 :** 첫 번째 Runner(`initHubData`)에서 `hubRepository.saveAll(hublist)`을 실행하는 트랜잭션이 **아직 커밋(commit)되지 않은 상태**에서 두 번째 Runner(`initHubConnectionData`)가 시작되어 `hubRepository.findAll()`을 실행할 수 있습니다. 데이터베이스 트랜잭션 내에서 변경된 내용은 해당 트랜잭션이 커밋되기 전까지는 일반적으로 다른 트랜잭션에서 보이지 않습니다. 스프링이 Runner들의 순서를 지키더라도, 첫 번째 Runner의 트랜잭션이 완전히 완료되고 커밋되기를 기다리지 않고 즉시 두 번째 Runner를 시작할 수 있기 때문에 이런 문제가 발생합니다.

## **❗ 해결 방안**

하나의 `CommandLineRunner` 내에서 순차적으로 실행하거나, 하나의 `@Transactional` 서비스 메소드 내에서 모든 작업을 수행해야 합니다.

저는 구현의 편의성을 위해 하나의 CommandLineRunner 내에서 순차 실행 했습니다.

- HubDataInitializer
    
    ```json
    package com.i4u.hub.infrastructure.config;
    
    import com.i4u.hub.domain.model.Hub;
    import com.i4u.hub.domain.model.HubConnection;
    import com.i4u.hub.domain.repository.HubConnectionRepository;
    import com.i4u.hub.domain.repository.HubRepository;
    import lombok.RequiredArgsConstructor;
    import lombok.extern.slf4j.Slf4j;
    import org.springframework.boot.CommandLineRunner;
    import org.springframework.context.annotation.Bean;
    import org.springframework.context.annotation.Configuration;
    import org.springframework.context.annotation.DependsOn;
    import org.springframework.core.annotation.Order;
    
    import java.util.*;
    import java.util.stream.Collectors;
    
    @Slf4j
    @Configuration
    @RequiredArgsConstructor
    public class HubDataInitializer {
    
        private final HubRepository hubRepository;
        private final HubConnectionRepository hubConnectionRepository;
    
        @Bean(name = "initHubData")
        @Order(1)
        public CommandLineRunner initHubData() {
            UUID hub1Uuid = UUID.fromString("00000000-0000-0000-0000-000000000001");
            UUID hub2Uuid = UUID.fromString("00000000-0000-0000-0000-000000000002");
            UUID hub3Uuid = UUID.fromString("00000000-0000-0000-0000-000000000003");
            UUID hub4Uuid = UUID.fromString("00000000-0000-0000-0000-000000000004");
            UUID hub5Uuid = UUID.fromString("00000000-0000-0000-0000-000000000005");
            UUID hub6Uuid = UUID.fromString("00000000-0000-0000-0000-000000000006");
            UUID hub7Uuid = UUID.fromString("00000000-0000-0000-0000-000000000007");
            UUID hub8Uuid = UUID.fromString("00000000-0000-0000-0000-000000000008");
            UUID hub9Uuid = UUID.fromString("00000000-0000-0000-0000-000000000009");
            UUID hub10Uuid = UUID.fromString("00000000-0000-0000-0000-000000000010");
            UUID hub11Uuid = UUID.fromString("00000000-0000-0000-0000-000000000011");
            UUID hub12Uuid = UUID.fromString("00000000-0000-0000-0000-000000000012");
            UUID hub13Uuid = UUID.fromString("00000000-0000-0000-0000-000000000013");
            UUID hub14Uuid = UUID.fromString("00000000-0000-0000-0000-000000000014");
            UUID hub15Uuid = UUID.fromString("00000000-0000-0000-0000-000000000015");
            UUID hub16Uuid = UUID.fromString("00000000-0000-0000-0000-000000000016");
            UUID hub17Uuid = UUID.fromString("00000000-0000-0000-0000-000000000017");
    
            List<Hub> hublist = Arrays.asList(
                    Hub.builder().hubName("서울특별시 센터").address("서울특별시 송파구 송파대로 55")
                            .latitude(37.4742027808565).longitude(127.123621185562).managerId(hub1Uuid).build(),
                    Hub.builder().hubName("경기 북부 센터").address("경기도 고양시 덕양구 권율대로 570")
                            .latitude(37.6403771056018).longitude(126.87379545786).managerId(hub2Uuid).build(),
                    Hub.builder().hubName("경기 남부 센터").address("경기도 이천시 덕평로 257-21")
                            .latitude(37.1896213142136).longitude(127.375050006958).managerId(hub3Uuid).build(),
                    Hub.builder().hubName("부산광역시 센터").address("부산 동구 중앙대로 206")
                            .latitude(35.117605126596).longitude(129.045060216345).managerId(hub4Uuid).build(),
                    Hub.builder().hubName("대구광역시 센터").address("대구 북구 태평로 161")
                            .latitude(35.8758849492106).longitude(128.596129208483).managerId(hub5Uuid).build(),
                    Hub.builder().hubName("인천광역시 센터").address("인천 남동구 정각로 29")
                            .latitude(37.4560499608337).longitude(126.705255744089).managerId(hub6Uuid).build(),
                    Hub.builder().hubName("광주광역시 센터").address("광주 서구 내방로 111")
                            .latitude(35.1600994105234).longitude(126.851461925213).managerId(hub7Uuid).build(),
                    Hub.builder().hubName("대전광역시 센터").address("대전 서구 둔산로 100")
                            .latitude(36.3503849976553).longitude(127.384633005948).managerId(hub8Uuid).build(),
                    Hub.builder().hubName("울산광역시 센터").address("울산 남구 중앙로 201")
                            .latitude(35.5390270962011).longitude(129.311356392207).managerId(hub9Uuid).build(),
                    Hub.builder().hubName("세종특별자치시 센터").address("세종특별자치시 한누리대로 2130")
                            .latitude(36.4800579897497).longitude(127.289039408864).managerId(hub10Uuid).build(),
                    Hub.builder().hubName("강원특별자치도 센터").address("강원특별자치도 춘천시 중앙로 1")
                            .latitude(37.8800729197963).longitude(127.727907820318).managerId(hub11Uuid).build(),
                    Hub.builder().hubName("충청북도 센터").address("충북 청주시 상당구 상당로 82")
                            .latitude(36.6353867908159).longitude(127.491428436987).managerId(hub12Uuid).build(),
                    Hub.builder().hubName("충청남도 센터").address("충남 홍성군 홍북읍 충남대로 21")
                            .latitude(36.6590416999343).longitude(126.673057036952).managerId(hub13Uuid).build(),
                    Hub.builder().hubName("전북특별자치도 센터").address("전북특별자치도 전주시 완산구 효자로 225")
                            .latitude(35.8194621650578).longitude(127.106396942356).managerId(hub14Uuid).build(),
                    Hub.builder().hubName("전라남도 센터").address("전남 무안군 삼향읍 오룡길 1")
                            .latitude(34.8174727676363).longitude(126.465415935304).managerId(hub15Uuid).build(),
                    Hub.builder().hubName("경상북도 센터").address("경북 안동시 풍천면 도청대로 455")
                            .latitude(36.5761205474728).longitude(128.505722686385).managerId(hub16Uuid).build(),
                    Hub.builder().hubName("경상남도 센터").address("경남 창원시 의창구 중앙대로 300")
                            .latitude(35.2378032514675).longitude(128.691940442146).managerId(hub17Uuid).build()
            );
    
            return args -> {
                log.info("Hub 데이터 초기화 시작");
                // 기존 데이터 확인
                long count = hubRepository.count();
                if (count > 0) {
                    log.info("이미 {} 개의 Hub 데이터가 존재합니다. 초기화를 건너뜁니다.", count);
                    return;
                }
    
                hubRepository.saveAll(hublist);
                log.info("Hub 데이터 초기화 완료");
            };
        }
    
        @Bean
        @Order(2)
        @DependsOn("initHubData")
        public CommandLineRunner initHubConnectionData() {
            return args -> {
                try {
                    log.info("Hub Connection 데이터 초기화 시작");
    
                    // 기존 데이터 확인
                    long count = hubConnectionRepository.count();
                    if (count > 0) {
                        log.info("이미 {} 개의 Hub Connection 데이터가 존재합니다. 초기화를 건너뜁니다.", count);
                        return;
                    }
    
                    List<Hub> allHubs = hubRepository.findAll();
                    if (allHubs.isEmpty()) {
                        log.warn("Hub 데이터가 존재하지 않습니다. Hub Connection 초기화를 중단합니다.");
                        return;
                    }
    
                    log.info("총 {} 개의 Hub 데이터를 읽었습니다.", allHubs.size());
    
                    Map<String, Hub> hubMap = allHubs.stream()
                            .collect(Collectors.toMap(Hub::getHubName, hub -> hub));
    
                    List<HubConnection> connections = new ArrayList<>();
    
                    // 경기 남부 센터 연결
                    addConnection(connections, hubMap, "경기 남부 센터", "경기 북부 센터", 90, 69);
                    addConnection(connections, hubMap, "경기 남부 센터", "서울특별시 센터", 52, 52);
                    addConnection(connections, hubMap, "경기 남부 센터", "인천광역시 센터", 80, 66);
                    addConnection(connections, hubMap, "경기 남부 센터", "강원특별자치도 센터", 139, 119);
                    addConnection(connections, hubMap, "경기 남부 센터", "경상북도 센터", 186, 155);
                    addConnection(connections, hubMap, "경기 남부 센터", "대전광역시 센터", 112, 96);
                    addConnection(connections, hubMap, "경기 남부 센터", "대구광역시 센터", 240, 187);
    
                    // 대전광역시 센터 연결
                    addConnection(connections, hubMap, "대전광역시 센터", "충청남도 센터", 87, 63);
                    addConnection(connections, hubMap, "대전광역시 센터", "충청북도 센터", 39, 46);
                    addConnection(connections, hubMap, "대전광역시 센터", "세종특별자치시 센터", 22, 25);
                    addConnection(connections, hubMap, "대전광역시 센터", "전북특별자치도 센터", 85, 74);
                    addConnection(connections, hubMap, "대전광역시 센터", "광주광역시 센터", 168, 113);
                    addConnection(connections, hubMap, "대전광역시 센터", "전라남도 센터", 229, 152);
                    addConnection(connections, hubMap, "대전광역시 센터", "경기 남부 센터", 110, 86);
                    addConnection(connections, hubMap, "대전광역시 센터", "대구광역시 센터", 151, 106);
    
                    // 대구광역시 센터 연결
                    addConnection(connections, hubMap, "대구광역시 센터", "경상북도 센터", 112, 74);
                    addConnection(connections, hubMap, "대구광역시 센터", "경상남도 센터", 94, 75);
                    addConnection(connections, hubMap, "대구광역시 센터", "부산광역시 센터", 112, 81);
                    addConnection(connections, hubMap, "대구광역시 센터", "울산광역시 센터", 109, 87);
                    addConnection(connections, hubMap, "대구광역시 센터", "경기 남부 센터", 235, 155);
                    addConnection(connections, hubMap, "대구광역시 센터", "대전광역시 센터", 152, 105);
    
                    // 경상북도 센터 연결
                    addConnection(connections, hubMap, "경상북도 센터", "경기 남부 센터", 200, 132);
                    addConnection(connections, hubMap, "경상북도 센터", "대구광역시 센터", 104, 75);
    
                    log.info("총 {} 개의 Hub Connection 데이터를 저장합니다.", connections.size());
                    hubConnectionRepository.saveAll(connections);
                    log.info("Hub Connection 데이터 초기화 완료");
                } catch (Exception e) {
                    log.error("Hub Connection 데이터 초기화 중 오류 발생: {}", e.getMessage(), e);
                    throw e;
                }
            };
        }
    
        private void addConnection(List<HubConnection> connections, Map<String, Hub> hubMap,
                                   String departureName, String arrivalName, Integer distance, Integer timeMinutes) {
            Hub departure = hubMap.get(departureName);
            Hub arrival = hubMap.get(arrivalName);
    
            if (departure != null && arrival != null) {
                HubConnection connection = HubConnection.builder()
                        .departureHub(departure)
                        .arrivalHub(arrival)
                        .distance(distance)
                        .hubToHubTime(timeMinutes)
                        .build();
    
                connections.add(connection);
                log.debug("연결 추가: {} → {}, 거리: {}km, 시간: {}분",
                        departureName, arrivalName, distance, timeMinutes);
            } else {
                log.warn("연결 추가 실패: {} → {}, 허브가 존재하지 않습니다.", departureName, arrivalName);
            }
        }
    }
    ```