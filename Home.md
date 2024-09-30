Welcome to the Istio-monitor-operator wiki!

## Reference

## [GoLang Basic](https://go-tour-ko.appspot.com/list)

## [Kubernetes Custom Controller with kubebuilder](https://jellybeanz.medium.com/kubernetes-custom-controller-with-kubebuilder-243ee5428f44)

## [Kubernetes Controller & Operator](https://kingofbackend.tistory.com/298)

---

## Setting Command

```bash
mkdir -p $HOME/projects/istio-monitor

cd $HOME/projects/istio-monitor

operator-sdk init --domain=istio-ops.meiko.co.kr --repo=github.com/ByeongHunKim/Istio-monitor-operator --plugins=go/v4

operator-sdk create api --group monitoring --version v1alpha1 --kind IstioMonitor --resource --controller

go get github.com/slack-go/slack

# git clone https://github.com/ByeongHunKim/Istio-monitor-operator.git

make generate

make install run

kubectl get crd | grep istiomonitors

```

## Istio Monitor Operator Spec

```yaml
apiVersion: monitoring.istio-ops.meiko.co.kr/v1alpha1
kind: IstioMonitor
metadata:
  name: sample-istio-monitor
spec:
  resourceTypes:
    - "EnvoyFilter"
  slackWebhookUrl: "<your-slack-hook-url>"
```