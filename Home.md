    /* eslint-disable */
    const UTBContentElem = ReactDOM.findDOMNode(document.getElementById('UTBContent'));
    if (UTBContentElem) {
      UTBContentElem.style.marginRight = '0px';
    }

    const docElemHeight = document.documentElement.clientHeight;
    const paginationElem = document.querySelector('.ant-pagination');
    const tableElem = ReactDOM.findDOMNode(document.querySelector('.ant-table'));
    const containerElem = ReactDOM.findDOMNode(document.getElementById('container'));
    const leftSectionElem = ReactDOM.findDOMNode(document.getElementById('leftSection'));
    const rightSectionElem = ReactDOM.findDOMNode(document.getElementById('rightSection'));
    const nullElem = ReactDOM.findDOMNode(document.getElementById('empty'));
    const workspaceElem = ReactDOM.findDOMNode(document.getElementById('workspace-content'));
    const innerElem = ReactDOM.findDOMNode(document.querySelector('.inner'));
    const resizerElem = ReactDOM.findDOMNode(document.querySelector('.Resizer'));
    /* eslint-enable */

    let topDistance = 0;
    const padding = 10;
    const boxPadding = 12;
    const bottomDistance = 48;
    let paginationElemHeight = 0;

    if (paginationElem) {
      const computedStyle = window.getComputedStyle(paginationElem, null);
      paginationElemHeight = parseFloat(computedStyle.getPropertyValue('height'), 10) +
        parseFloat(computedStyle.paddingTop) +
        parseFloat(computedStyle.paddingBottom) +
        parseFloat(computedStyle.marginTop) +
        parseFloat(computedStyle.marginBottom);
    }

    if (leftSectionElem && rightSectionElem) {
      topDistance = leftSectionElem.getBoundingClientRect().top;
      const sectionHeight = docElemHeight - topDistance -
        bottomDistance - padding;
      leftSectionElem.style.height = `${sectionHeight - boxPadding}px`;
      rightSectionElem.style.height = `${sectionHeight}px`;
      if (tableElem) {
        tableElem.style.height = `${sectionHeight - boxPadding - paginationElemHeight}px`;
        tableElem.style.overflow = 'auto';
      }
      if (innerElem) {
        innerElem.style.overflow = 'auto';
      }
      if (resizerElem) {
        resizerElem.style.height = `${sectionHeight}px`;
      }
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