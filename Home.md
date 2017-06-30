const docElemHeight = document.documentElement.clientHeight;
    /* eslint-disable */
    const containerElem = ReactDOM.findDOMNode(document.getElementById('container'));
    const leftSectionElem = ReactDOM.findDOMNode(document.getElementById('leftSection'));
    const rightSectionElem = ReactDOM.findDOMNode(document.getElementById('rightSection'));
    const nullElem = ReactDOM.findDOMNode(document.getElementById('empty'));
    const workspaceElem = ReactDOM.findDOMNode(document.getElementById('workspace-content'));
    /* eslint-enable */

    let topDistance = 0;
    const padding = 10;
    const boxPadding = 12;
    const bottomDistance = 48;

    if (leftSectionElem && rightSectionElem) {
      topDistance = leftSectionElem.getBoundingClientRect().top;
      const sectionHeight = docElemHeight - topDistance -
        bottomDistance - padding - boxPadding;
      leftSectionElem.style.height = `${sectionHeight}px`;
      rightSectionElem.style.height = `${sectionHeight}px`;
    }

    if (containerElem) {
      containerElem.style.overflow = 'auto';
      if (workspaceElem) {
        // FSP内嵌里面
        containerElem.style.height = `${docElemHeight - bottomDistance - padding - top}px`;
      } else {
        containerElem.style.height = `${docElemHeight - bottomDistance - padding}px`;
      }
    }

    if (nullElem) {
      const top = nullElem.getBoundingClientRect().top;
      nullElem.style.height = `${docElemHeight - top - bottomDistance - (2 * padding)}px`;
    }