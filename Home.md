###개발환경 파일럿 서버구성
1. 프로젝트관리: JIRA
 * https://t3qdev.atlassian.net
1. 형상관리: GitHub
 * https://github.com/t3qdev/nextg
1. 통합개발도구: Eclipse
 * Task Repository: https://t3qdev.atlassian.net
1. Maven Repository: Nexus
 * http://192.168.0.115:8080/nexus
1. 지속적 배포(Continuous Integration): Jenkins
 * http://192.168.0.115:8080/jenkins/
1. 품질관리: SonarQube
 * http://192.168.0.115:9000/
 * Plug-In
     * 테스트 커버리지: Cobertura
     * Java: SonarQube rule engine
     * Git: Git SCM Provider
1. 개발서버: Tomcat
 * http://192.168.0.115:8080/nextg

###개발환경 파일럿 시나리오
1. JIRA 
 * System Dashboard 보기
 * 이슈목록 조회
 * 이슈등록: 기사작성
1. GitHub
 * GitHub Repository: nextg
 * Protect branche: master
1. IDE(Eclipse) 
 * Clone 프로젝트: nextg
 * Add Task Repository 
 * Task List: "Assigned to me" JIRA Query 추가
1. Jenkins  
 * Maven Build: clean package cobertura:cobertura
 * WAS에 WAR Deploy
1. SonarQube
 * Dashboard 모니터링
     * 정적분석 결과 확인
     * 테스트 커버리지 확인
1. Tomcat
 * http://192.168.0.237:8080/article/list
